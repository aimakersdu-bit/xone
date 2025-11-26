<template>
  <div class="table-container">
    <table>
      <thead>
        <tr>
          <th>引用ID</th>
          <th>类型</th>
          <th>标题</th>
          <th>提出方</th>
          <th>状态</th>
          <th>创建人</th>
          <th>负责人</th>
          <th>创建时间</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in tableData" :key="item.id" :class="{ selected: selectedRow === item.id }" @click="selectRow(item.id)">
          <td>{{ item.id }}</td>
          <td>{{ item.type }}</td>
          <td>{{ item.title }}</td>
          <td>{{ item.proposer }}</td>
          <td><span class="status" :class="item.statusClass">{{ item.status }}</span></td>
          <td>{{ item.creator }}</td>
          <td>{{ item.owner }}</td>
          <td>{{ item.createdDate }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const tableData = ref([
  { id: '#247908', type: '【电信】', title: '电信系统新增排班功能', proposer: '客户服务部(消费者…', status: '审核通过', statusClass: 'status-approved', creator: '李昌昊', owner: '李昌昊', createdDate: '2025-11-25' },
  { id: '#247748', type: '信审系统', title: '信审系统对接图谱分析功能页面可全屏展开', proposer: '产金风控部', status: '审核通过', statusClass: 'status-approved', creator: '殷欣', owner: '殷欣', createdDate: '2025-11-24' },
  { id: '#247701', type: '【电信】', title: '外呼系统详情增加优惠券状态,电销详情页客户行为…', proposer: '客户服务部(消费者…', status: '审核通过', statusClass: 'status-approved', creator: '李昌昊', owner: '李昌昊', createdDate: '2025-11-24' },
  { id: '#247605', type: '企业版', title: '企业版送问题修复', proposer: '科技产品中心-智能应…', status: '审核通过', statusClass: 'status-approved', creator: '石滋', owner: '石滋', createdDate: '2025-11-24' },
  { id: '#247509', type: '催收', title: '催收法诉对接-5期', proposer: '资产保全部', status: '审核通过', statusClass: 'status-approved', creator: '唐伟健', owner: '唐伟健', createdDate: '2025-11-24' },
  { id: '#247507', title: '催收调解机构接入-弘晖机构催记回传对接', proposer: '资产保全部', status: '审核通过', statusClass: 'status-approved', creator: '唐伟健', owner: '唐伟健', createdDate: '2025-11-24' },
  { id: '#246950', type: '核销', title: '核销系统身份识别反正校险优化', proposer: '资产保全部', status: '完成', statusClass: 'status-completed', creator: '宋冰', owner: '宋冰', createdDate: '2025-11-19' },
])

const selectedRow = ref(null)

const selectRow = (rowId) => {
  selectedRow.value = rowId
}
</script>

<style scoped>
.table-container {
  padding: 0 24px;
}
table {
  width: 100%;
  border-collapse: collapse;
}
th, td {
  padding: 16px;
  text-align: left;
  border-bottom: 1px solid #e8e8e8;
}
th {
  background-color: #f7f8fa;
}
tr {
  transition: background-color 0.3s ease;
}
.status {
  padding: 4px 8px;
  border-radius: 4px;
  color: white;
}
.status-approved {
  background-color: #e8f3ff;
  color: #3a84ff;
}
.status-completed {
  background-color: #f6ffed;
  color: #52c41a;
}
tr:hover {
  background-color: #f5f5f5;
  cursor: pointer;
}
tr.selected {
  background-color: #e8f3ff;
}
</style>
