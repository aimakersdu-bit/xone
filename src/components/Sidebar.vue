<template>
  <div class="sidebar-container">
    <div class="logo-section">
      <img src="/logo.png" alt="Logo" class="logo-img" />
      <span>纳米科技产品中心-智</span>
      <i class="arrow-down"></i>
    </div>
    <div class="actions-section">
      <button class="new-item-btn">新建事项</button>
    </div>
    <nav class="navigation-menu">
      <ul>
        <li v-for="item in menuItems" :key="item.name">
          <a href="#" :class="{ active: activeItem === item.name }" @click.prevent="setActive(item.name)">
            <i :class="item.icon"></i> {{ item.name }}
            <span v-if="item.badge" class="badge">{{ item.badge }}</span>
          </a>
        </li>
      </ul>
    </nav>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const activeItem = ref('空间首页')

const menuItems = ref([
  { name: '空间首页', icon: 'icon-home' },
  { name: '度量看板', icon: 'icon-dashboard' },
  { name: '项目管理', icon: 'icon-projects' },
  { name: '任务看板', icon: 'icon-tasks' },
  { name: '工作台', icon: 'icon-work', badge: '33' },
  { name: '动态', icon: 'icon-dynamics' },
  { name: '需求管理', icon: 'icon-demands' },
  { name: '代码管理', icon: 'icon-demands' },
  { name: '流水线', icon: 'icon-demands' },
  { name: '制品仓库', icon: 'icon-demands' },
])

const setActive = (itemName) => {
  activeItem.value = itemName
}
</script>

<style scoped>
.sidebar-container {
  width: 240px;
  background: #f7f8fa;
  border-right: 1px solid #e8e8e8;
  padding: 16px;
  color: #333;
}
.logo-section {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
}
.logo-img {
  width: 32px;
  height: 32px;
  margin-right: 10px;
}
.new-item-btn {
  width: 100%;
  padding: 10px;
  background: #3a84ff;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  margin-bottom: 20px;
}
.navigation-menu ul {
  list-style: none;
  padding: 0;
  margin: 0;
}
.navigation-menu li a {
  display: block;
  padding: 12px 16px;
  text-decoration: none;
  color: #333;
  border-radius: 6px;
  transition: background-color 0.3s ease;
}
.navigation-menu li a:hover, .navigation-menu li a.active {
  background: #e8f3ff;
  color: #3a84ff;
  cursor: pointer;
}
.badge {
  background: #ff4d4f;
  color: white;
  border-radius: 10px;
  padding: 2px 6px;
  font-size: 12px;
  float: right;
}
/* Basic icon placeholders */
[class^="icon-"] {
  display: inline-block;
  width: 16px;
  height: 16px;
  margin-right: 10px;
  background-color: #ccc; /* Placeholder color */
}
</style>
