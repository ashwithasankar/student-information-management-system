<script>
  export let active = "";
  export let onSelect = () => {};

  const menus = [
    "Dashboard",
    "Students",
    "Attendance",
    "Reports",
    "Settings"
  ];
</script>

<aside class="sidebar">
  <h2>SIMS</h2>

  {#each menus as menu}
    <button
      class:active={active === menu}
      on:click={() => onSelect(menu)}
    >
      {menu}
    </button>
  {/each}
</aside>

<style>
.sidebar{
  width:250px;
  background:#8B5E3C;
  padding:20px;
  display:flex;
  flex-direction:column;
  gap:12px;
}

.sidebar h2{
  color:white;
  text-align:center;
  margin-bottom:20px;
}

.sidebar button{
  padding:14px;
  border:none;
  background:transparent;
  color:white;
  border-radius:10px;
  cursor:pointer;
  text-align:left;
}

.sidebar button.active,
.sidebar button:hover{
  background:white;
  color:#8B5E3C;
}
</style>