<script>
  let students = [
    { id: 1, name: "Arun Kumar", present: true },
    { id: 2, name: "Priya", present: false },
    { id: 3, name: "Rahul", present: true },
    { id: 4, name: "Divya", present: true }
  ];
</script>

<div class="attendance">

  <h2>Attendance</h2>
  <p>Mark today's attendance</p>

  <table>

    <thead>
      <tr>
        <th>Student Name</th>
        <th>Present</th>
      </tr>
    </thead>

    <tbody>

      {#each students as student}

      <tr>

        <td>{student.name}</td>

        <td>
          <input
            type="checkbox"
            bind:checked={student.present}
          />
        </td>

      </tr>

      {/each}

    </tbody>

  </table>

</div>

<style>

.attendance{
padding:20px;
}

h2{
color:#4E342E;
margin-bottom:5px;
}

p{
color:#777;
margin-bottom:20px;
}

table{
width:100%;
background:white;
border-collapse:collapse;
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

input{
width:18px;
height:18px;
cursor:pointer;
}

</style>