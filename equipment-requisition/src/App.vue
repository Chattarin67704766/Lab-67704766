<script setup>
import EquipmentTable from './components/EquipmentTable.vue'
</script>

<template>
  <div class="app-container">
    <h1>ระบบข้อมูลการเบิกอุปกรณ์</h1>
    <p class="subtitle">นายฉัตริน ทศหาร - รหัสนักศึกษา 67704766</p>
    <EquipmentTable />
  </div>
</template>

<style scoped>
.app-container {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
}

h1 {
  text-align: center;
  color: #2c3e50;
  font-size: 28px;
  margin-bottom: 5px;
}

.subtitle {
  text-align: center;
  color: #666;
  margin-bottom: 30px;
  font-size: 16px;
}
</style>
