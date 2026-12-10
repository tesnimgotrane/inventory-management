<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set your available budget to get item recommendations based on demand forecasts.</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget Slider Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Budget</h3>
        </div>
        <div class="budget-body">
          <div class="budget-display">
            {{ budget.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }) }}
          </div>
          <input
            type="range"
            min="5000"
            max="500000"
            step="1000"
            v-model.number="budget"
            class="budget-slider"
          />
          <div class="slider-labels">
            <span>$5,000</span>
            <span>$500,000</span>
          </div>
        </div>
      </div>

      <!-- Summary Stats -->
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-label">Items to Restock</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Total Cost</div>
          <div class="stat-value">
            {{ totalCost.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }) }}
          </div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Budget Remaining</div>
          <div class="stat-value" :class="budgetRemaining < 0 ? 'remaining-negative' : 'remaining-positive'">
            {{ budgetRemaining.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }) }}
          </div>
        </div>
      </div>

      <!-- Success Banner -->
      <div v-if="submitted" class="success-banner">
        Order <strong>{{ lastOrderNumber }}</strong> placed successfully! Expected delivery in 10 days.
        <router-link to="/orders" class="orders-link">Go to the Orders tab to view it.</router-link>
      </div>

      <!-- Error Banner -->
      <div v-if="submitError" class="error">{{ submitError }}</div>

      <!-- Recommendations Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items ({{ recommendations.length }})</h3>
          <button
            class="place-order-btn"
            :disabled="recommendations.length === 0 || submitting || submitted"
            @click="placeOrder"
          >
            {{ submitting ? 'Placing Order...' : submitted ? 'Order Placed' : 'Place Order' }}
          </button>
        </div>

        <div v-if="recommendations.length === 0" class="empty-state">
          No items can be restocked within this budget.
        </div>

        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>Item Name</th>
                <th>SKU</th>
                <th>Trend</th>
                <th>Qty to Order</th>
                <th>Unit Cost</th>
                <th>Subtotal</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.item_sku">
                <td>{{ item.item_name }}</td>
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td>{{ item.quantity.toLocaleString() }}</td>
                <td>{{ item.unit_cost.toLocaleString('en-US', { style: 'currency', currency: 'USD' }) }}</td>
                <td>{{ item.subtotal.toLocaleString('en-US', { style: 'currency', currency: 'USD' }) }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const allForecasts = ref([])
    const inventoryItems = ref([])
    const budget = ref(100000)
    const submitting = ref(false)
    const submitted = ref(false)
    const submitError = ref(null)
    const lastOrderNumber = ref(null)

    const recommendations = computed(() => {
      const sorted = [...allForecasts.value].sort(
        (a, b) => b.forecasted_demand - a.forecasted_demand
      )

      const result = []
      let remaining = budget.value

      for (const forecast of sorted) {
        const inventoryItem = inventoryItems.value.find(
          item => item.sku === forecast.item_sku
        )

        if (!inventoryItem || inventoryItem.unit_cost <= 0) continue

        const unitCost = inventoryItem.unit_cost
        const maxQty = Math.floor(remaining / unitCost)
        const qty = Math.min(forecast.forecasted_demand, maxQty)

        if (qty > 0) {
          result.push({
            item_sku: forecast.item_sku,
            item_name: forecast.item_name,
            quantity: qty,
            unit_cost: unitCost,
            subtotal: qty * unitCost,
            trend: forecast.trend
          })
          remaining -= qty * unitCost
        }
      }

      return result
    })

    const totalCost = computed(() =>
      recommendations.value.reduce((sum, item) => sum + item.subtotal, 0)
    )

    const budgetRemaining = computed(() => budget.value - totalCost.value)

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        const [forecastsData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({})
        ])
        allForecasts.value = forecastsData
        inventoryItems.value = inventoryData
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      submitting.value = true
      submitError.value = null
      try {
        const orderData = {
          customer: 'Internal Restocking',
          items: recommendations.value.map(item => ({
            sku: item.item_sku,
            name: item.item_name,
            quantity: item.quantity,
            unit_price: item.unit_cost
          })),
          warehouse: null,
          category: null
        }
        const result = await api.createOrder(orderData)
        submitted.value = true
        lastOrderNumber.value = result.order_number
      } catch (err) {
        submitError.value = err.message || 'Failed to place order'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(() => loadData())

    return {
      loading,
      error,
      budget,
      submitting,
      submitted,
      submitError,
      lastOrderNumber,
      recommendations,
      totalCost,
      budgetRemaining,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  /* inherits main-content padding */
}

.budget-body {
  padding: 0.5rem 0;
}

.budget-display {
  font-size: 2.5rem;
  font-weight: 700;
  color: #0f172a;
  text-align: center;
  margin-bottom: 1.25rem;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
  display: block;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
  transition: box-shadow 0.2s;
}

.budget-slider::-webkit-slider-thumb:hover {
  box-shadow: 0 1px 8px rgba(37, 99, 235, 0.5);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: none;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  margin-top: 0.5rem;
  font-size: 0.75rem;
  color: #64748b;
}

.remaining-negative {
  color: #dc2626;
}

.remaining-positive {
  color: #059669;
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  border-radius: 8px;
  padding: 1rem 1.25rem;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
}

.orders-link {
  color: #065f46;
  font-weight: 600;
  margin-left: 0.25rem;
  text-underline-offset: 2px;
}

.orders-link:hover {
  color: #047857;
}

.empty-state {
  padding: 2rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.75rem 2rem;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, opacity 0.2s;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
  opacity: 0.75;
}
</style>
