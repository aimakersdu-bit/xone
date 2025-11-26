<template>
  <div class="header-container">
    <div class="top-row">
      <div class="breadcrumbs">
        <a href="#">全部事项</a> /
        <a href="#">归档事项</a>
      </div>
      <div class="actions">
        <button>只看自己</button>
        <button class="primary">新建事项</button>
      </div>
    </div>
    <div class="bottom-row">
      <div class="filters">
        <input type="text" placeholder="类型" />
        <input type="text" placeholder="状态" />
        <input type="text" placeholder="创建人" />
        <input type="text" placeholder="负责人" />
        <button>重置</button>
      </div>
      <div class="view-options">
        <span>树状视图</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.header-container {
  padding: 16px 24px;
  border-bottom: 1px solid #e8e8e8;
}

.top-row, .bottom-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.breadcrumbs a {
  text-decoration: none;
  color: #3a84ff;
}

.actions button {
  margin-left: 10px;
  padding: 8px 16px;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  background-color: white;
  cursor: pointer;
}

.actions button.primary {
  background-color: #3a84ff;
  color: white;
  border-color: #3a84ff;
}

.filters input {
  margin-right: 10px;
  padding: 8px 12px;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
}
</style>
