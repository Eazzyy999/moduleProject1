<template>
  <div id="app">
    <h1>Відділ кадрів</h1>
    <EmployeeList 
      :employees="employees" 
      @delete-request="handleDelete"
    />
  </div>
</template>

<script>
import EmployeeList from './components/EmployeeList.vue';

export default {
  components: {
    EmployeeList
  },
  data() {
    return {
      employees: JSON.parse(localStorage.getItem('employees')) || [
  {
    id: 1,
    fullName: "Остапенко Микола Васильович",
    passport: "КН 123456",
    education: "Вища",
    specialty: "Комп'ютерні науки",
    position: "Team Lead",
    salary: 75000
  },
  {
    id: 2,
    fullName: "Мельник Марина Ігорівна",
    passport: "АА 987654",
    education: "Середня спеціальна",
    specialty: "Бухгалтерський облік",
    position: "Головний бухгалтер",
    salary: 42000
  },
  {
    id: 3,
    fullName: "Гончар Андрій Петрович",
    passport: "ММ 456123",
    education: "Вища",
    specialty: "Правознавство",
    position: "Юрист",
    salary: 35000
  },
  {
    id: 4,
    fullName: "Коваленко Олена Вікторівна",
    passport: "ВВ 741852",
    education: "Магістр",
    specialty: "Менеджмент",
    position: "HR-менеджер",
    salary: 28000
  },
  {
    id: 5,
    fullName: "Шевченко Сергій Олександрович",
    passport: "СС 369258",
    education: "Середня",
    specialty: "Технічне обслуговування",
    position: "Адміністратор офісу",
    salary: 18500
  },
  {
    id: 6,
    fullName: "Бондаренко Ігор Володимирович",
    passport: "ТТ 159753",
    education: "Вища",
    specialty: "Системний аналіз",
    position: "Аналітик даних",
    salary: 55000
  }
]
    }; 
  },
  watch: {
    employees: {
      handler(newValue) {
        localStorage.setItem('employees', JSON.stringify(newValue));
      },
      deep: true 
    }
  },
  methods: {
    handleDelete(id) {
      this.employees = this.employees.filter(person => person.id !== id);
    }
  }
}
</script>