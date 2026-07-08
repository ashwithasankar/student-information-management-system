<script>
  let darkMode = false;

  function logout() {
    alert("Logged Out Successfully");
  }
</script>

<div class="settings">

  <h2>Settings</h2>
  <p>Application Preferences</p>

  <div class="card">

    <div class="item">

      <span>Dark Mode</span>

      <input
        type="checkbox"
        bind:checked={darkMode}
      />

    </div>

    <div class="item">

      <span>Notifications</span>

      <input
        type="checkbox"
        checked
      />

    </div>

    <button on:click={logout}>
      Logout
    </button>

  </div>

</div>

<style>

.settings{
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

.card{
background:white;
padding:25px;
border-radius:15px;
box-shadow:0 8px 20px rgba(0,0,0,.08);
max-width:500px;
}

.item{
display:flex;
justify-content:space-between;
align-items:center;
margin-bottom:20px;
font-size:16px;
}

button{
width:100%;
padding:12px;
background:#8B5E3C;
color:white;
border:none;
border-radius:10px;
cursor:pointer;
font-size:16px;
}

button:hover{
background:#6F4E37;
}

</style>