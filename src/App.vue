<template>
  <div class="container mt-5">
    <h2 class="text-center mb-4">Employee Management System</h2>

    <!-- Employee Form -->
    <form @submit.prevent="saveEmployee" class="card p-4 mb-4">
      <div class="row">
        <div class="col-md-6 mb-3">
          <input v-model="employee.name" class="form-control" placeholder="Employee Name" required />
        </div>
        <div class="col-md-6 mb-3">
          <input v-model="employee.designation" class="form-control" placeholder="Designation" required />
        </div>
        <div class="col-md-6 mb-3">
          <input v-model="employee.department" class="form-control" placeholder="Department" required />
        </div>
        <div class="col-md-6 mb-3">
          <input v-model="employee.salary" type="number" class="form-control" placeholder="Salary" required />
        </div>
      </div>

      <button class="btn btn-primary">
        {{ employee.id ? 'Update Employee' : 'Add Employee' }}
      </button>
    </form>

    <!-- Employee Table -->
    <table class="table table-bordered table-striped">
      <thead class="table-dark">
        <tr>
          <th>ID</th>
          <th>Name</th>
          <th>Designation</th>
          <th>Department</th>
          <th>Salary</th>
          <th>Actions</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="emp in employees" :key="emp.id">
          <td>{{ emp.id }}</td>
          <td>{{ emp.name }}</td>
          <td>{{ emp.designation }}</td>
          <td>{{ emp.department }}</td>
          <td>{{ emp.salary }}</td>
          <td>
            <button class="btn btn-warning btn-sm me-2" @click="editEmployee(emp)">Edit</button>
            <button class="btn btn-danger btn-sm" @click="deleteEmployee(emp.id)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  data() {
    return {
      employees: [],
      employee: {
        name: '',
        designation: '',
        department: '',
        salary: ''
      },
      apiUrl: 'https://69fa3c58c509a40d3aa418bc.mockapi.io/employees'
    }
  },

  mounted() {
    this.fetchEmployees()
  },

  methods: {
    fetchEmployees() {
      axios.get(this.apiUrl)
        .then(res => {
          this.employees = res.data
        })
    },

    saveEmployee() {
      if (this.employee.id) {
        axios.put(`${this.apiUrl}/${this.employee.id}`, this.employee)
          .then(() => {
            this.fetchEmployees()
            this.resetForm()
          })
      } else {
        axios.post(this.apiUrl, this.employee)
          .then(() => {
            this.fetchEmployees()
            this.resetForm()
          })
      }
    },

    editEmployee(emp) {
      this.employee = { ...emp }
    },

    deleteEmployee(id) {
      axios.delete(`${this.apiUrl}/${id}`)
        .then(() => {
          this.fetchEmployees()
        })
    },

    resetForm() {
      this.employee = {
        name: '',
        designation: '',
        department: '',
        salary: ''
      }
    }
  }
}
</script>