<template>
  <div class="tabs-container">
    <ul class="tabs-nav">
      <li class="active"><a href="#">全部事项</a></li>
      <li><a href="#">归档事项</a></li>
    </ul>
  </div>
</template>

<style scoped>
.tabs-container {
  border-bottom: 1px solid #e8e8e8;
}

.tabs-nav {
  display: flex;
  list-style: none;
  padding: 0 24px;
  margin: 0;
}

.tabs-nav li a {
  padding: 12px 16px;
  display: block;
  text-decoration: none;
  color: #333;
  border-bottom: 2px solid transparent;
}

.tabs-nav li.active a {
  color: #3a84ff;
  border-bottom-color: #3a84ff;
}
</style>
