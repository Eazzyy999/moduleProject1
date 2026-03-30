<template>
  <div class="employee-list">
    <input class="filter-input" v-model = "query"/>

    <div v-if="filteredList.length > 0">
      <EmployeeForm
        v-for="emp in filteredList" 
        :key="emp.id"
        :id="emp.id"
        :full-name="emp.fullName"
        :passport="emp.passport"
        :education="emp.education"
        :specialty="emp.specialty"
        :position="emp.position"
        :salary="emp.salary"
        @remove-item="$emit('delete-request', $event)"
      />
    </div>
    <p v-else>Нікого не знайдено</p>
  </div>
</template>

<script>
import EmployeeForm from './EmployeeForm.vue';

export default {
  components: { EmployeeForm },
  props: {
    employees: Array
  },
  data() {
    return {
      query: ''
    }
  },
  computed: {

  filteredList() {
    return this.employees.filter(e => e.fullName.includes(this.query));
  }
} }
</script>