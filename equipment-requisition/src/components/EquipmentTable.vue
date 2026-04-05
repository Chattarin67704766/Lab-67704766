<script setup>
import { ref, onMounted } from 'vue'

// เปลี่ยน URL นี้เป็น Webhook URL จาก n8n Workflow 2
const API_URL = 'http://localhost:5678/webhook/equipment-requisition'

const equipments = ref([])
const loading = ref(true)
const error = ref(null)

async function fetchEquipments() {
  loading.value = true
  error.value = null
  try {
    const response = await fetch(API_URL)
    if (!response.ok) throw new Error('ไม่สามารถดึงข้อมูลได้')
    const data = await response.json()
    equipments.value = data
  } catch (err) {
    error.value = err.message
    // ใช้ข้อมูลตัวอย่างเมื่อยังไม่ได้เชื่อมต่อ API
    equipments.value = [
      { name: 'นายฉัตริน ทศหาร', equipment: 'ปากกา', quantity: '5', date: '2569-04-05' },
      { name: 'นางสาวสมหญิง ใจดี', equipment: 'กรรไกร', quantity: '2', date: '2569-04-05' },
      { name: 'นายสมชาย รักเรียน', equipment: 'เทปกาว', quantity: '3', date: '2569-04-04' },
      { name: 'นางสาวพิมพ์ สวยงาม', equipment: 'แฟ้มเอกสาร', quantity: '10', date: '2569-04-04' },
      { name: 'นายวิชัย เก่งมาก', equipment: 'คัตเตอร์', quantity: '4', date: '2569-04-03' }
    ]
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchEquipments()
})
</script>

<template>
  <div class="table-container">
    <div v-if="loading" class="loading">กำลังโหลดข้อมูล...</div>

    <div v-if="error" class="error-banner">
      <strong>หมายเหตุ:</strong> ยังไม่ได้เชื่อมต่อ API ({{ error }}) - แสดงข้อมูลตัวอย่าง
    </div>

    <table v-if="!loading && equipments.length > 0">
      <thead>
        <tr>
          <th>ลำดับ</th>
          <th>ชื่อ-นามสกุล (ผู้เบิก)</th>
          <th>รายการอุปกรณ์</th>
          <th>จำนวน</th>
          <th>วันที่เบิก</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(item, index) in equipments" :key="index">
          <td>{{ index + 1 }}</td>
          <td>{{ item.name }}</td>
          <td>{{ item.equipment }}</td>
          <td>{{ item.quantity }}</td>
          <td>{{ item.date }}</td>
        </tr>
      </tbody>
    </table>

    <div v-if="!loading && equipments.length === 0" class="no-data">
      ไม่พบข้อมูลการเบิกอุปกรณ์
    </div>

    <button class="refresh-btn" @click="fetchEquipments" :disabled="loading">
      โหลดข้อมูลใหม่
    </button>
  </div>
</template>

<style scoped>
.table-container {
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  padding: 20px;
}

.loading {
  text-align: center;
  padding: 40px;
  color: #666;
  font-size: 18px;
}

.error-banner {
  background: #fff3cd;
  color: #856404;
  border: 1px solid #ffc107;
  border-radius: 6px;
  padding: 10px 15px;
  margin-bottom: 15px;
  font-size: 14px;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 15px;
}

thead {
  background: #4CAF50;
  color: white;
}

th {
  padding: 12px 15px;
  text-align: left;
  font-weight: 600;
}

td {
  padding: 10px 15px;
  border-bottom: 1px solid #eee;
  color: #333;
}

tbody tr:hover {
  background: #f5f5f5;
}

tbody tr:nth-child(even) {
  background: #fafafa;
}

tbody tr:nth-child(even):hover {
  background: #f0f0f0;
}

.no-data {
  text-align: center;
  padding: 40px;
  color: #999;
}

.refresh-btn {
  display: block;
  margin: 20px auto 0;
  padding: 10px 25px;
  background: #4CAF50;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 15px;
  cursor: pointer;
  transition: background 0.2s;
}

.refresh-btn:hover {
  background: #45a049;
}

.refresh-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
}
</style>
