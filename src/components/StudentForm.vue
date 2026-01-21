<template>
  <div class="form-container">
    <h2 class="form-title">🎓 Students Details</h2>

    <!-- Form Grid -->
    <div class="form-grid">
      <!-- Left Column -->
      <div class="form-column">
        <input v-model="name" placeholder="Name" />
        <input v-model="dob" type="date" placeholder="Date of Birth" />
        <input v-model="age" type="number" placeholder="Age" />
        <input v-model="email" placeholder="Email" />
        <input v-model="bloodGroup" placeholder="Blood Group" />
      </div>

      <!-- Right Column -->
      <div class="form-column">
        <input v-model="fatherName" placeholder="Father's Name" />
        <input v-model="motherName" placeholder="Mother's Name" />
        <input v-model="collegeName" placeholder="College Name" />
        <select v-model="educationStatus">
          <option value="">Education Status</option>
          <option>School Student</option>
          <option>College Student</option>
        </select>
        <input v-model="degree" placeholder="Degree (if any)" />
      </div>
    </div>

    <!-- Last Fields (vertical) -->
    <div class="form-column-vertical">
      <input v-model="interests" placeholder="Area of Interest" />
      <select v-model="maritalStatus">
        <option value="">Marital Status</option>
        <option>Married</option>
        <option>Unmarried</option>
      </select>
    </div>

    <!-- Buttons -->
    <div class="button-group">
      <button @click="addStudent" class="submit-btn">Submit</button>
      <button @click="downloadCSV" class="download-btn">Download Excel</button>
    </div>

    <!-- Students List -->
    <h3 class="students-title">All Students</h3>
    <ul class="students-list">
      <li v-for="(student, index) in students" :key="index">
        {{ student.name }} | {{ student.dob }} | {{ student.age }} | {{ student.email }} | {{ student.bloodGroup }} | 
        {{ student.fatherName }} | {{ student.motherName }} | {{ student.collegeName }} | {{ student.educationStatus }} | {{ student.degree }} | 
        {{ student.interests }} | {{ student.maritalStatus }}
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: "", dob: "", age: "", email: "", bloodGroup: "",
      fatherName: "", motherName: "", collegeName: "", educationStatus: "", degree: "",
      interests: "", maritalStatus: "", students: []
    }
  },
  methods: {
    addStudent() {
      if(
        this.name && this.dob && this.age && this.email && this.bloodGroup &&
        this.fatherName && this.motherName && this.collegeName &&
        this.educationStatus && this.degree && this.interests && this.maritalStatus
      ) {
        this.students.push({
          name: this.name, dob: this.dob, age: this.age, email: this.email, bloodGroup: this.bloodGroup,
          fatherName: this.fatherName, motherName: this.motherName, collegeName: this.collegeName,
          educationStatus: this.educationStatus, degree: this.degree,
          interests: this.interests, maritalStatus: this.maritalStatus
        });
        // reset fields
        this.name = ""; this.dob = ""; this.age = ""; this.email = "";
        this.bloodGroup = ""; this.fatherName = ""; this.motherName = "";
        this.collegeName = ""; this.educationStatus = ""; this.degree = "";
        this.interests = ""; this.maritalStatus = "";
      } else {
        alert("Please fill all fields!");
      }
    },
    downloadCSV() {
      const rows = [
        ["Name","DOB","Age","Email","Blood Group","Father","Mother","College","Education Status","Degree","Interests","Marital Status"],
        ...this.students.map(s => [
          s.name,s.dob,s.age,s.email,s.bloodGroup,s.fatherName,s.motherName,
          s.collegeName,s.educationStatus,s.degree,s.interests,s.maritalStatus
        ])
      ];
      const csvContent = rows.map(e => e.join(",")).join("\n");
      const blob = new Blob([csvContent], { type: "text/csv" });
      const link = document.createElement("a");
      link.href = URL.createObjectURL(blob);
      link.download = "students.csv";
      link.click();
    }
  }
}
</script>

<style scoped>
/* Container */
.form-container {
  max-width: 700px;
  margin: 40px auto;
  padding: 30px;
  background-color: #f4f6fa;
  border-radius: 15px;
  box-shadow: 0 6px 18px rgba(0,0,0,0.1);
  font-family: 'Arial', sans-serif;
}

/* Title */
.form-title {
  text-align: center;
  color: #333;
  margin-bottom: 25px;
}

/* Form Grid: 2 columns */
.form-grid {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.form-column {
  flex: 1;
  min-width: 250px;
  display: flex;
  flex-direction: column;
}

/* Last two fields vertical */
.form-column-vertical {
  display: flex;
  flex-direction: column;
  margin-top: 15px;
}

input, select {
  margin: 8px 0;
  padding: 12px;
  border-radius: 8px;
  border: 1px solid #ccc;
  font-size: 14px;
  transition: 0.3s;
}

input:focus, select:focus {
  border-color: #5b8def;
  box-shadow: 0 0 5px rgba(91, 141, 239, 0.3);
}

/* Buttons */
.button-group {
  display: flex;
  gap: 15px;
  margin-top: 20px;
}

button {
  flex: 1;
  padding: 12px 0;
  border-radius: 10px;
  border: none;
  font-weight: 600;
  cursor: pointer;
  transition: 0.3s;
}

.submit-btn {
  background: linear-gradient(90deg,#5b8def,#3a5bcc);
  color: #fff;
}

.submit-btn:hover {
  background: linear-gradient(90deg,#3a5bcc,#5b8def);
  transform: translateY(-2px);
}

.download-btn {
  background-color: #ff6b6b;
  color: #fff;
}

.download-btn:hover {
  background-color: #ff4b4b;
  transform: translateY(-2px);
}

/* Students List */
.students-title {
  margin-top: 30px;
  color: #333;
}

.students-list {
  margin-top: 10px;
  list-style-type: none;
  padding-left: 0;
}

.students-list li {
  background-color: #e9eef7;
  margin: 5px 0;
  padding: 10px 12px;
  border-radius: 8px;
  word-wrap: break-word;
}
</style>
