<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Recommendations</h2>
      <p>AI-powered restocking based on demand forecasts</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Success state after order placement -->
      <div v-if="orderSuccess" class="card success-card">
        <div class="success-header">
          <span class="success-icon">&#10003;</span>
          <div>
            <h3>Order Submitted Successfully</h3>
            <p>Your restocking order has been placed.</p>
          </div>
        </div>
        <div class="success-details">
          <div class="success-detail">
            <span class="detail-label">Order Number</span>
            <span class="detail-value">{{ orderResult.order_number }}</span>
          </div>
          <div class="success-detail">
            <span class="detail-label">Expected Delivery</span>
            <span class="detail-value">{{ formatDate(orderResult.expected_delivery) }}</span>
          </div>
          <div class="success-detail">
            <span class="detail-label">Total Cost</span>
            <span class="detail-value">{{ formatCurrency(orderResult.total_cost) }}</span>
          </div>
        </div>
        <button class="btn-secondary" @click="resetOrder">Place Another Order</button>
      </div>

      <template v-else>
        <!-- Budget card -->
        <div class="card budget-card">
          <div class="card-header">
            <h3 class="card-title">Budget Configuration</h3>
          </div>
          <div class="budget-controls">
            <div class="budget-display">
              <span class="budget-label">Budget: {{ formatCurrency(budget) }}</span>
              <span class="remaining-label" :class="{ 'over-budget': remaining < 0 }">
                Remaining: {{ formatCurrency(remaining) }}
              </span>
            </div>
            <input
              type="range"
              class="budget-slider"
              :min="0"
              :max="maxBudget"
              :step="1000"
              v-model.number="budget"
            />
            <div class="budget-range-labels">
              <span>{{ formatCurrency(0) }}</span>
              <span>{{ formatCurrency(maxBudget) }}</span>
            </div>
          </div>
        </div>

        <!-- Recommendations table -->
        <div class="card">
          <div class="card-header">
            <h3 class="card-title">Recommendations</h3>
            <span class="card-subtitle">{{ includedItems.length }} items selected for {{ formatCurrency(selectedTotal) }}</span>
          </div>
          <div class="table-container">
            <table>
              <thead>
                <tr>
                  <th>Item Name</th>
                  <th>SKU</th>
                  <th>Trend</th>
                  <th>Qty to Order</th>
                  <th>Unit Cost</th>
                  <th>Total Cost</th>
                  <th>Status</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="item in recommendations" :key="item.item_sku">
                  <td>{{ item.item_name }}</td>
                  <td><code class="sku-code">{{ item.item_sku }}</code></td>
                  <td>
                    <span :class="['badge', item.trend]">{{ item.trend }}</span>
                  </td>
                  <td>{{ item.quantity.toLocaleString() }}</td>
                  <td>{{ formatCurrency(item.unit_cost) }}</td>
                  <td><strong>{{ formatCurrency(item.item_total) }}</strong></td>
                  <td>
                    <span v-if="item.included" class="badge success">Included</span>
                    <span v-else class="badge neutral">Excluded</span>
                  </td>
                </tr>
                <tr v-if="recommendations.length === 0">
                  <td colspan="7" class="empty-row">No restocking recommendations at this time.</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- Summary + action -->
        <div class="action-bar">
          <p class="summary-text">
            <strong>{{ includedItems.length }}</strong> item(s) selected for
            <strong>{{ formatCurrency(selectedTotal) }}</strong> total
          </p>
          <button
            class="btn-primary"
            :disabled="includedItems.length === 0 || submitting"
            @click="placeOrder"
          >
            {{ submitting ? 'Submitting...' : 'Place Order' }}
          </button>
        </div>

        <div v-if="submitError" class="error">{{ submitError }}</div>
      </template>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

// Sort order: increasing first, then stable, then decreasing
const TREND_ORDER = { increasing: 0, stable: 1, decreasing: 2 }

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const submitError = ref(null)
    const orderSuccess = ref(false)
    const orderResult = ref(null)

    const demandForecasts = ref([])
    // Map: sku -> unit_cost
    const unitCostMap = ref({})

    const maxBudget = computed(() => {
      let total = 0
      for (const item of demandForecasts.value) {
        const quantity = Math.max(0, item.forecasted_demand - item.current_demand)
        if (quantity <= 0) continue
        const unit_cost = unitCostMap.value[item.item_sku]
        if (unit_cost == null) continue
        total += quantity * unit_cost
      }
      // Round up to nearest $10,000
      return Math.ceil(total / 10000) * 10000
    })

    const budget = ref(0)

    const recommendations = computed(() => {
      const items = []
      for (const item of demandForecasts.value) {
        const quantity = Math.max(0, item.forecasted_demand - item.current_demand)
        if (quantity <= 0) continue
        const unit_cost = unitCostMap.value[item.item_sku]
        if (unit_cost == null) continue
        const item_total = quantity * unit_cost
        items.push({
          item_name: item.item_name,
          item_sku: item.item_sku,
          trend: item.trend,
          quantity,
          unit_cost,
          item_total,
          included: false // will be set below
        })
      }

      // Sort: increasing → stable → decreasing
      items.sort((a, b) => {
        const aOrder = TREND_ORDER[a.trend] ?? 99
        const bOrder = TREND_ORDER[b.trend] ?? 99
        return aOrder - bOrder
      })

      // Greedy budget fill
      let running = 0
      for (const item of items) {
        if (running + item.item_total <= budget.value) {
          item.included = true
          running += item.item_total
        } else {
          item.included = false
        }
      }

      return items
    })

    const includedItems = computed(() => recommendations.value.filter(i => i.included))

    const selectedTotal = computed(() => includedItems.value.reduce((sum, i) => sum + i.item_total, 0))

    const remaining = computed(() => budget.value - selectedTotal.value)

    const formatCurrency = (value) => {
      return (value ?? 0).toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 })
    }

    const formatDate = (dateString) => {
      const date = new Date(dateString)
      if (isNaN(date.getTime())) return dateString
      return date.toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
    }

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        const [forecasts, inventory] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory()
        ])
        demandForecasts.value = forecasts

        // Build SKU -> unit_cost map from inventory
        const map = {}
        for (const item of inventory) {
          map[item.sku] = item.unit_cost
        }
        unitCostMap.value = map

        // Default budget = 50% of maxBudget (computed after data is set)
        budget.value = Math.round(maxBudget.value * 0.5 / 1000) * 1000
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (includedItems.value.length === 0) return
      submitting.value = true
      submitError.value = null
      try {
        const result = await api.createRestockingOrder({
          items: includedItems.value.map(item => ({
            sku: item.item_sku,
            name: item.item_name,
            quantity: item.quantity,
            unit_cost: item.unit_cost
          })),
          budget: budget.value
        })
        orderResult.value = result
        orderSuccess.value = true
      } catch (err) {
        submitError.value = 'Failed to submit order: ' + err.message
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    const resetOrder = () => {
      orderSuccess.value = false
      orderResult.value = null
      submitError.value = null
    }

    onMounted(loadData)

    return {
      loading,
      error,
      submitting,
      submitError,
      orderSuccess,
      orderResult,
      maxBudget,
      budget,
      recommendations,
      includedItems,
      selectedTotal,
      remaining,
      formatCurrency,
      formatDate,
      placeOrder,
      resetOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

.budget-card {
  margin-bottom: 1.25rem;
}

.budget-controls {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.budget-display {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.budget-label {
  font-size: 1rem;
  font-weight: 600;
  color: #0f172a;
}

.remaining-label {
  font-size: 0.938rem;
  font-weight: 500;
  color: #059669;
}

.remaining-label.over-budget {
  color: #dc2626;
}

.budget-slider {
  width: 100%;
  height: 6px;
  accent-color: #2563eb;
  cursor: pointer;
}

.budget-range-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #64748b;
}

.card-subtitle {
  font-size: 0.875rem;
  color: #64748b;
  font-weight: 500;
}

.sku-code {
  font-family: 'Courier New', Courier, monospace;
  font-size: 0.813rem;
  background: #f1f5f9;
  padding: 0.125rem 0.375rem;
  border-radius: 4px;
  color: #475569;
}

.badge.neutral {
  background: #f1f5f9;
  color: #475569;
}

.empty-row {
  text-align: center;
  color: #64748b;
  padding: 2rem;
}

.action-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.25rem;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  margin-bottom: 1.25rem;
}

.summary-text {
  color: #334155;
  font-size: 0.938rem;
}

.btn-primary {
  padding: 0.625rem 1.5rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.btn-secondary {
  padding: 0.625rem 1.5rem;
  background: white;
  color: #2563eb;
  border: 1px solid #2563eb;
  border-radius: 6px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-secondary:hover {
  background: #eff6ff;
}

/* Success card */
.success-card {
  border-color: #a7f3d0;
  background: #f0fdf4;
}

.success-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.25rem;
}

.success-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 2.5rem;
  height: 2.5rem;
  background: #059669;
  color: white;
  border-radius: 50%;
  font-size: 1.25rem;
  font-weight: 700;
  flex-shrink: 0;
}

.success-header h3 {
  font-size: 1.125rem;
  font-weight: 700;
  color: #065f46;
  margin-bottom: 0.25rem;
}

.success-header p {
  font-size: 0.875rem;
  color: #047857;
}

.success-details {
  display: flex;
  gap: 2rem;
  margin-bottom: 1.25rem;
  flex-wrap: wrap;
}

.success-detail {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.detail-label {
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: #047857;
}

.detail-value {
  font-size: 1rem;
  font-weight: 700;
  color: #065f46;
}
</style>
