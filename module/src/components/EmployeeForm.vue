<template>
    <div>
        <form class = 'EmployeeForm'>
        <div>{{ fullName }} </div>
        <div>{{ passport }}</div>
        <div>{{ education }}</div>
        <div>{{ specialty }}</div>
        <div> {{ position }}</div>
        <div> {{ salary }}</div>
        <button @click="$emit('remove-item', id)">Вилучити</button>
        </form>
    </div>
</template>

<script>
    export default {
    name: "EmployeeForm",
    props: {
    id: {
      type: Number
    },
    fullName: {
      type: String,
      default: 'ПІБ не вказано'
    },
    passport: {
      type: String,
      default: ''
    },
    education: {
      type: String,
      default: 'Середня'
    },
    specialty: {
      type: String,
      default: 'Загальна'
    },
    position: {
      type: String,
      default: 'Співробітник'
    },
    salary: {
      type: Number,
      default: 0
    }
}
}
</script>

<style lang="scss" scoped>

</style>