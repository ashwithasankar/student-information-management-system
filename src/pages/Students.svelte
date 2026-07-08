<script>
  let search = "";

  let students = [
    {
      regNo: "23CS001",
      name: "Arun Kumar",
      department: "CSE",
      year: "III",
      phone: "9876543210"
    },
    {
      regNo: "23ECE002",
      name: "Priya",
      department: "ECE",
      year: "II",
      phone: "9123456789"
    }, 
     {
    regNo: "23CS003",
    name: "Rahul",
    department: "CSE",
    year: "III",
    phone: "9012345678"
  },
  {
    regNo: "23ECE004",
    name: "Divya",
    department: "ECE",
    year: "II",
    phone: "9988776655"
  }
  ];

  $: filteredStudents = students.filter(student =>
    student.name.toLowerCase().includes(search.toLowerCase()) ||
    student.regNo.toLowerCase().includes(search.toLowerCase())
  );

  function addStudent() {
    alert("Add Student Form - Coming Next");
  }

  function editStudent(student) {
    alert(`Edit ${student.name}`);
  }

  function deleteStudent(student) {
    if (confirm(`Delete ${student.name}?`)) {
      students = students.filter(s => s.regNo !== student.regNo);
    }
  }
</script>

<div class="students-page">

  <div class="header">

    <div>
      <h2>Students</h2>
      <p>Manage student records</p>
    </div>

    <button on:click={addStudent}>
      ➕ Add Student
    </button>

  </div>

  <input
    class="search"
    type="text"
    placeholder="Search by Name or Register Number..."
    bind:value={search}
  />

  <table>

    <thead>
      <tr>
        <th>Reg No</th>
        <th>Name</th>
        <th>Department</th>
        <th>Year</th>
        <th>Phone</th>
        <th>Action</th>
      </tr>
    </thead>

    <tbody>

      {#if filteredStudents.length === 0}

      <tr>
        <td colspan="6">
          No students found.
        </td>
      </tr>

      {:else}

      {#each filteredStudents as student}

      <tr>

        <td>{student.regNo}</td>

        <td>{student.name}</td>

        <td>{student.department}</td>

        <td>{student.year}</td>

        <td>{student.phone}</td>

        <td>

          <button
            class="edit"
            on:click={() => editStudent(student)}>
            Edit
          </button>

          <button
            class="delete"
            on:click={() => deleteStudent(student)}>
            Delete
          </button>

        </td>

      </tr>

      {/each}

      {/if}

    </tbody>

  </table>

</div>

<style>
.students-page{
  padding:10px;
}

.header{
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:20px;
}

.header h2{
  margin:0;
  color:#4E342E;
}

.header p{
  margin-top:5px;
  color:#777;
}

.header button{
  background:#8B5E3C;
  color:white;
  border:none;
  padding:12px 18px;
  border-radius:10px;
  cursor:pointer;
}

.search{
  width:100%;
  padding:12px;
  border:1px solid #ddd;
  border-radius:10px;
  margin-bottom:20px;
}

table{
  width:100%;
  border-collapse:collapse;
  background:white;
  border-radius:12px;
  overflow:hidden;
}

th{
  background:#8B5E3C;
  color:white;
  padding:14px;
}

td{
  padding:14px;
  text-align:center;
  border-bottom:1px solid #eee;
}

.edit{
  background:#F4A261;
  color:white;
  border:none;
  padding:8px 12px;
  border-radius:6px;
  cursor:pointer;
  margin-right:8px;
}

.delete{
  background:#D9534F;
  color:white;
  border:none;
  padding:8px 12px;
  border-radius:6px;
  cursor:pointer;
}
</style>