<template>
  <div id="app" class="container mt-4">
    <ul class="nav nav-tabs" id="myTab" role="tablist">
      <li class="nav-item" role="presentation">
        <button class="nav-link active" id="grades-tab" data-bs-toggle="tab" data-bs-target="#grades" type="button" role="tab" aria-controls="grades" aria-selected="true">Cálculo de calificaciones</button>
      </li>
      <li class="nav-item" role="presentation">
        <button class="nav-link" id="register-tab" data-bs-toggle="tab" data-bs-target="#register" type="button" role="tab" aria-controls="register" aria-selected="false">Formulario de registro</button>
      </li>
    </ul>
    
    <div class="tab-content p-3 border border-top-0 rounded-bottom" id="myTabContent">
      <!-- Pestaña de Cálculo de Calificaciones -->
      <div class="tab-pane fade show active" id="grades" role="tabpanel" aria-labelledby="grades-tab">
        <h2 class="mb-4">Cálculo de calificaciones</h2>
        
        <div class="row">
          <div class="col-md-6">
            <form @submit.prevent="calculateGrade">
              <div class="mb-3">
                <label for="grade1" class="form-label">Nota 1 (10-70)</label>
                <input type="number" class="form-control" id="grade1" v-model="grades.grade1" 
                    @blur="validateGrade('grade1')" min="10" max="70">
                <div class="text-danger" v-if="errors.grade1">{{ errors.grade1 }}</div>
              </div>
              
              <div class="mb-3">
                <label for="grade2" class="form-label">Nota 2 (10-70)</label>
                <input type="number" class="form-control" id="grade2" v-model="grades.grade2" 
                    @blur="validateGrade('grade2')" min="10" max="70">
                <div class="text-danger" v-if="errors.grade2">{{ errors.grade2 }}</div>
              </div>
              
              <div class="mb-3">
                <label for="grade3" class="form-label">Nota 3 (10-70)</label>
                <input type="number" class="form-control" id="grade3" v-model="grades.grade3" 
                    @blur="validateGrade('grade3')" min="10" max="70">
                <div class="text-danger" v-if="errors.grade3">{{ errors.grade3 }}</div>
              </div>
              
              <div class="mb-3">
                <label for="attendance" class="form-label">Asistencia (0-100%)</label>
                <input type="number" class="form-control" id="attendance" v-model="grades.attendance" 
                    @blur="validateAttendance" min="0" max="100">
                <div class="text-danger" v-if="errors.attendance">{{ errors.attendance }}</div>
              </div>
              
              <button type="submit" class="btn btn-primary">Calcular</button>
            </form>
          </div>
          
          <div class="col-md-6">
            <div v-if="calculationResult" class="result-container p-3 mt-4 rounded" 
                :class="{'bg-success': calculationResult.approved, 'bg-danger': !calculationResult.approved}">
              <h4>Resultado:</h4>
              <p>Promedio: {{ calculationResult.average.toFixed(2) }}</p>
              <p>Asistencia: {{ calculationResult.attendance }}%</p>
              <p><strong>{{ calculationResult.message }}</strong></p>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Pestaña de Formulario de Registro -->
      <div class="tab-pane fade" id="register" role="tabpanel" aria-labelledby="register-tab">
        <h2 class="mb-4">Formulario de registro</h2>
        
        <!-- Alerta de éxito (se muestra después de enviar) -->
        <div class="alert alert-success alert-dismissible fade show" role="alert" v-if="showSuccessAlert">
          <strong>¡Éxito!</strong> El registro se ha realizado correctamente.
          <button type="button" class="btn-close" @click="showSuccessAlert = false"></button>
        </div>
        
        <div class="row">
          <div class="col-md-8">
            <form @submit.prevent="submitForm">
              <div class="mb-3">
                <label for="name" class="form-label">Nombre</label>
                <input type="text" class="form-control" id="name" v-model="register.name" 
                    @blur="validateName" :class="{'is-invalid': errors.name}">
                <div class="alert alert-warning mt-2 py-2" role="alert" v-if="errors.name">
                  <i class="bi bi-exclamation-triangle-fill"></i> {{ errors.name }}
                </div>
              </div>
              
              <div class="mb-3">
                <label for="email" class="form-label">Correo electrónico</label>
                <input type="email" class="form-control" id="email" v-model="register.email" 
                    @blur="validateEmail" :class="{'is-invalid': errors.email}">
                <div class="alert alert-warning mt-2 py-2" role="alert" v-if="errors.email">
                  <i class="bi bi-exclamation-triangle-fill"></i> {{ errors.email }}
                </div>
              </div>
              
              <div class="mb-3">
                <label for="password" class="form-label">Contraseña</label>
                <input type="password" class="form-control" id="password" v-model="register.password" 
                    @blur="validatePassword" :class="{'is-invalid': errors.password}">
                <div class="alert alert-warning mt-2 py-2" role="alert" v-if="errors.password">
                  <i class="bi bi-exclamation-triangle-fill"></i> {{ errors.password }}
                </div>
              </div>
              
              <div class="mb-3">
                <label for="confirmPassword" class="form-label">Repetir contraseña</label>
                <input type="password" class="form-control" id="confirmPassword" 
                    v-model="register.confirmPassword" @blur="validateConfirmPassword" 
                    :class="{'is-invalid': errors.confirmPassword}">
                <div class="alert alert-warning mt-2 py-2" role="alert" v-if="errors.confirmPassword">
                  <i class="bi bi-exclamation-triangle-fill"></i> {{ errors.confirmPassword }}
                </div>
              </div>
              
              <button type="submit" class="btn btn-primary" :disabled="!isFormValid">
                <span v-if="loading" class="spinner-border spinner-border-sm" role="status"></span>
                {{ loading ? 'Enviando...' : 'Enviar' }}
              </button>
            </form>
          </div>
          
          <div class="col-md-4">
            <div class="card">
              <div class="card-header">
                Estado del formulario
              </div>
              <div class="card-body">
                <div class="alert" :class="formStatus.class" role="alert">
                  {{ formStatus.message }}
                </div>
                <ul class="list-group list-group-flush">
                  <li class="list-group-item d-flex justify-content-between align-items-center">
                    Nombre
                    <span :class="{'text-success': !errors.name, 'text-danger': errors.name}">
                      <i class="bi" :class="{'bi-check-circle-fill': !errors.name, 'bi-x-circle-fill': errors.name}"></i>
                    </span>
                  </li>
                  <li class="list-group-item d-flex justify-content-between align-items-center">
                    Email
                    <span :class="{'text-success': !errors.email, 'text-danger': errors.email}">
                      <i class="bi" :class="{'bi-check-circle-fill': !errors.email, 'bi-x-circle-fill': errors.email}"></i>
                    </span>
                  </li>
                  <li class="list-group-item d-flex justify-content-between align-items-center">
                    Contraseña
                    <span :class="{'text-success': !errors.password, 'text-danger': errors.password}">
                      <i class="bi" :class="{'bi-check-circle-fill': !errors.password, 'bi-x-circle-fill': errors.password}"></i>
                    </span>
                  </li>
                  <li class="list-group-item d-flex justify-content-between align-items-center">
                    Confirmación
                    <span :class="{'text-success': !errors.confirmPassword, 'text-danger': errors.confirmPassword}">
                      <i class="bi" :class="{'bi-check-circle-fill': !errors.confirmPassword, 'bi-x-circle-fill': errors.confirmPassword}"></i>
                    </span>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      grades: {
        grade1: null,
        grade2: null,
        grade3: null,
        attendance: null
      },
      register: {
        name: '',
        email: '',
        password: '',
        confirmPassword: ''
      },
      errors: {
        grade1: '',
        grade2: '',
        grade3: '',
        attendance: '',
        name: '',
        email: '',
        password: '',
        confirmPassword: ''
      },
      calculationResult: null,
      showSuccessAlert: false,
      loading: false
    };
  },
  computed: {
    isFormValid() {
      return this.register.name && 
             this.register.email && 
             this.register.password && 
             this.register.confirmPassword && 
             !this.errors.name && 
             !this.errors.email && 
             !this.errors.password && 
             !this.errors.confirmPassword;
    },
    formStatus() {
      if (this.isFormValid) {
        return {
          class: 'alert-success',
          message: 'Todos los campos son válidos. Puedes enviar el formulario.'
        };
      } else {
        return {
          class: 'alert-info',
          message: 'Completa todos los campos correctamente para habilitar el envío.'
        };
      }
    }
  },
  methods: {
    // Métodos para validar calificaciones
    validateGrade(field) {
      const value = this.grades[field];
      
      if (value === null || value === '') {
        this.errors[field] = 'Este campo es requerido';
        return false;
      }
      
      if (value < 10 || value > 70) {
        this.errors[field] = 'La nota debe estar entre 10 y 70';
        return false;
      }
      
      this.errors[field] = '';
      return true;
    },
    
    validateAttendance() {
      const value = this.grades.attendance;
      
      if (value === null || value === '') {
        this.errors.attendance = 'Este campo es requerido';
        return false;
      }
      
      if (value < 0 || value > 100) {
        this.errors.attendance = 'La asistencia debe estar entre 0 y 100';
        return false;
      }
      
      this.errors.attendance = '';
      return true;
    },
    
    calculateGrade() {
      // Validar todos los campos
      const isGrade1Valid = this.validateGrade('grade1');
      const isGrade2Valid = this.validateGrade('grade2');
      const isGrade3Valid = this.validateGrade('grade3');
      const isAttendanceValid = this.validateAttendance();
      
      if (!isGrade1Valid || !isGrade2Valid || !isGrade3Valid || !isAttendanceValid) {
        return;
      }
      
      // Calcular promedio ponderado
      const average = (this.grades.grade1 * 0.35) + 
                     (this.grades.grade2 * 0.35) + 
                     (this.grades.grade3 * 0.30);
      
      // Determinar si aprueba
      const approved = average >= 40 && this.grades.attendance >= 80;
      
      this.calculationResult = {
        average: average,
        attendance: this.grades.attendance,
        approved: approved,
        message: approved ? 'Aprobado' : 'Reprobado'
      };
    },
    
    // Métodos para validar formulario de registro
    validateName() {
      if (!this.register.name) {
        this.errors.name = 'El nombre es requerido';
        return false;
      }
      
      if (this.register.name.length < 3) {
        this.errors.name = 'El nombre debe tener al menos 3 caracteres';
        return false;
      }
      
      this.errors.name = '';
      return true;
    },
    
    validateEmail() {
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      
      if (!this.register.email) {
        this.errors.email = 'El correo es requerido';
        return false;
      }
      
      if (!emailRegex.test(this.register.email)) {
        this.errors.email = 'Formato de correo inválido';
        return false;
      }
      
      this.errors.email = '';
      return true;
    },
    
    validatePassword() {
      if (!this.register.password) {
        this.errors.password = 'La contraseña es requerida';
        return false;
      }
      
      if (this.register.password.length < 6) {
        this.errors.password = 'La contraseña debe tener al menos 6 caracteres';
        return false;
      }
      
      this.errors.password = '';
      return true;
    },
    
    validateConfirmPassword() {
      if (!this.register.confirmPassword) {
        this.errors.confirmPassword = 'Debe confirmar la contraseña';
        return false;
      }
      
      if (this.register.password !== this.register.confirmPassword) {
        this.errors.confirmPassword = 'Las contraseñas no coinciden';
        return false;
      }
      
      this.errors.confirmPassword = '';
      return true;
    },
    
    submitForm() {
      // Validar todos los campos
      const isNameValid = this.validateName();
      const isEmailValid = this.validateEmail();
      const isPasswordValid = this.validatePassword();
      const isConfirmPasswordValid = this.validateConfirmPassword();
      
      if (!isNameValid || !isEmailValid || !isPasswordValid || !isConfirmPasswordValid) {
        return;
      }
      
      this.loading = true;
      
      // Simular envío de formulario (con timeout para mostrar el spinner)
      setTimeout(() => {
        // Mostrar alerta de éxito
        this.showSuccessAlert = true;
        
        // Limpiar formulario
        this.register = {
          name: '',
          email: '',
          password: '',
          confirmPassword: ''
        };
        
        // Limpiar errores
        this.errors.name = '';
        this.errors.email = '';
        this.errors.password = '';
        this.errors.confirmPassword = '';
        
        this.loading = false;
      }, 1500);
    }
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
}

.result-container {
  color: white;
}

.nav-tabs .nav-link.active {
  font-weight: bold;
}

/* Iconos de Bootstrap */
@import url("https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.3/font/bootstrap-icons.css");

.alert-warning {
  background-color: #fff3cd;
  border-color: #ffecb5;
  color: #664d03;
}

.list-group-item {
  padding: 0.5rem 0.75rem;
}
</style>