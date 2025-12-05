<template>
  <div class="report-visualization">
    <!-- 核心数据概览 -->
    <div class="overview-cards">
      <el-card class="overview-card income-card">
        <div class="card-content">
          <div class="card-icon">
            <el-icon><ArrowUp /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-label">总收入</div>
            <div class="card-value">¥{{ formatNumber(reportData.total_income) }}</div>
            <div class="card-change" v-if="reportData.comparison">
              <span :class="reportData.comparison.income_change >= 0 ? 'increase' : 'decrease'">
                {{ reportData.comparison.income_change >= 0 ? '↑' : '↓' }}{{ Math.abs(reportData.comparison.income_change) }}%
              </span>
              <span class="change-label">较上期</span>
            </div>
          </div>
        </div>
      </el-card>

      <el-card class="overview-card expense-card">
        <div class="card-content">
          <div class="card-icon">
            <el-icon><ArrowDown /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-label">总支出</div>
            <div class="card-value">¥{{ formatNumber(reportData.total_expense) }}</div>
            <div class="card-change" v-if="reportData.comparison">
              <span :class="reportData.comparison.expense_change >= 0 ? 'increase' : 'decrease'">
                {{ reportData.comparison.expense_change >= 0 ? '↑' : '↓' }}{{ Math.abs(reportData.comparison.expense_change) }}%
              </span>
              <span class="change-label">较上期</span>
            </div>
          </div>
        </div>
      </el-card>

      <el-card class="overview-card balance-card">
        <div class="card-content">
          <div class="card-icon">
            <el-icon><Wallet /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-label">净余额</div>
            <div class="card-value">¥{{ formatNumber(reportData.balance) }}</div>
            <div class="card-change" v-if="reportData.comparison">
              <span :class="reportData.comparison.balance_change >= 0 ? 'increase' : 'decrease'">
                {{ reportData.comparison.balance_change >= 0 ? '↑' : '↓' }}{{ Math.abs(reportData.comparison.balance_change) }}%
              </span>
              <span class="change-label">较上期</span>
            </div>
          </div>
        </div>
      </el-card>

      <el-card class="overview-card transaction-card">
        <div class="card-content">
          <div class="card-icon">
            <el-icon><List /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-label">交易类型</div>
            <div class="card-value">{{ Object.keys(reportData.category_stats || {}).length }}</div>
          </div>
        </div>
      </el-card>
    </div>

    <!-- 图表区域 -->
    <div class="charts-container">
      <!-- 收入分类占比饼图 -->
      <el-card class="chart-card">
        <div class="card-header">
          <h3>收入分类占比</h3>
        </div>
        <div class="chart-content">
          <v-chart :option="incomePieOption" :autoresize="true" v-if="incomePieOption.data && incomePieOption.data.length > 0" />
          <el-empty v-else description="暂无收入分类数据" />
        </div>
      </el-card>

      <!-- 支出分类占比饼图 -->
      <el-card class="chart-card">
        <div class="card-header">
          <h3>支出分类占比</h3>
        </div>
        <div class="chart-content">
          <v-chart :option="expensePieOption" :autoresize="true" v-if="expensePieOption.data && expensePieOption.data.length > 0" />
          <el-empty v-else description="暂无支出分类数据" />
        </div>
      </el-card>
    </div>

    <!-- 分类详情表格 -->
    <el-card class="details-card">
      <div class="card-header">
        <h3>分类详情</h3>
      </div>
      <el-table :data="categoryDetails" border stripe style="width: 100%" v-if="categoryDetails.length > 0">
        <el-table-column prop="category" label="分类" width="180" />
        <el-table-column prop="income" label="收入" width="180" align="right" :formatter="formatAmount" />
        <el-table-column prop="expense" label="支出" width="180" align="right" :formatter="formatAmount" />
        <el-table-column prop="count" label="交易笔数" width="120" align="center" />
        <el-table-column prop="income_percentage" label="收入占比" width="120" align="center" :formatter="formatPercentage" />
        <el-table-column prop="expense_percentage" label="支出占比" width="120" align="center" :formatter="formatPercentage" />
      </el-table>
      <el-empty v-else description="暂无分类数据" />
    </el-card>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { ArrowUp, ArrowDown, Wallet, List } from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'
import VChart from 'vue-echarts'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { PieChart } from 'echarts/charts'
import { TitleComponent, TooltipComponent, LegendComponent } from 'echarts/components'
import * as echarts from 'echarts'

use([CanvasRenderer, PieChart, TitleComponent, TooltipComponent, LegendComponent])

const props = defineProps({
  reportData: {
    type: Object,
    required: true
  }
})

// 格式化数字，保留两位小数
const formatNumber = (number) => {
  return Number(number || 0).toFixed(2).replace(/\B(?=(\d{3})+(?!\d))/g, ',')
}

// 格式化金额
const formatAmount = ({ row, column }) => {
  return `¥${formatNumber(row[column.prop])}`
}

// 格式化百分比
const formatPercentage = ({ row, column }) => {
  return `${Number(row[column.prop] || 0).toFixed(2)}%`
}

// 生成分类详情数据
const categoryDetails = computed(() => {
  const categories = props.reportData.category_stats || {}
  return Object.entries(categories).map(([category, stats]) => ({
    category,
    income: stats.income || 0,
    expense: stats.expense || 0,
    count: stats.count || 0,
    income_percentage: stats.income_percentage || 0,
    expense_percentage: stats.expense_percentage || 0
  }))
})

// 收入分类占比饼图配置
const incomePieOption = computed(() => {
  const categories = props.reportData.category_stats || {}
  const incomeData = Object.entries(categories)
    .filter(([_, stats]) => stats.income > 0)
    .map(([category, stats]) => ({
      value: stats.income,
      name: category
    }))

  return {
    tooltip: {
      trigger: 'item',
      formatter: '{b}: {c} ({d}%)'
    },
    legend: {
      orient: 'vertical',
      left: 'left'
    },
    series: [
      {
        name: '收入分类',
        type: 'pie',
        radius: '70%',
        data: incomeData,
        emphasis: {
          itemStyle: {
            shadowBlur: 10,
            shadowOffsetX: 0,
            shadowColor: 'rgba(0, 0, 0, 0.5)'
          }
        },
        label: {
          formatter: '{b}: {d}%'
        }
      }
    ]
  }
})

// 支出分类占比饼图配置
const expensePieOption = computed(() => {
  const categories = props.reportData.category_stats || {}
  const expenseData = Object.entries(categories)
    .filter(([_, stats]) => stats.expense > 0)
    .map(([category, stats]) => ({
      value: stats.expense,
      name: category
    }))

  return {
    tooltip: {
      trigger: 'item',
      formatter: '{b}: {c} ({d}%)'
    },
    legend: {
      orient: 'vertical',
      left: 'left'
    },
    series: [
      {
        name: '支出分类',
        type: 'pie',
        radius: '70%',
        data: expenseData,
        emphasis: {
          itemStyle: {
            shadowBlur: 10,
            shadowOffsetX: 0,
            shadowColor: 'rgba(0, 0, 0, 0.5)'
          }
        },
        label: {
          formatter: '{b}: {d}%'
        }
      }
    ]
  }
})
</script>

<style scoped>
.report-visualization {
  padding: 20px;
}

.overview-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-bottom: 20px;
}

.overview-card {
  transition: all 0.3s ease;
}

.overview-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

.card-content {
  display: flex;
  align-items: center;
  padding: 10px;
}

.card-icon {
  font-size: 32px;
  margin-right: 15px;
}

.income-card .card-icon {
  color: #67c23a;
}

.expense-card .card-icon {
  color: #f56c6c;
}

.balance-card .card-icon {
  color: #409eff;
}

.transaction-card .card-icon {
  color: #909399;
}

.card-info {
  flex: 1;
}

.card-label {
  font-size: 14px;
  color: #909399;
  margin-bottom: 5px;
}

.card-value {
  font-size: 24px;
  font-weight: bold;
  color: #303133;
  margin-bottom: 5px;
}

.card-change {
  font-size: 12px;
}

.card-change .increase {
  color: #67c23a;
}

.card-change .decrease {
  color: #f56c6c;
}

.change-label {
  color: #909399;
  margin-left: 5px;
}

.charts-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 20px;
  margin-bottom: 20px;
}

.chart-card {
  height: 400px;
}

.card-header {
  border-bottom: 1px solid #ebeef5;
  padding-bottom: 10px;
  margin-bottom: 10px;
}

.card-header h3 {
  margin: 0;
  font-size: 16px;
  font-weight: bold;
  color: #303133;
}

.chart-content {
  height: calc(100% - 40px);
}

.details-card {
  margin-bottom: 20px;
}
</style>
