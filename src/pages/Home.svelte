<script>
import Attendance from "./Attendance.svelte";
import Reports from "./Reports.svelte";
import Settings from "./Settings.svelte";
import Sidebar from "../components/Sidebar.svelte";
import Dashboard from "./Dashboard.svelte";
import Students from "./Students.svelte";
  let active = "Dashboard";

  const menus = [
    "Dashboard",
    "Students",
    "Attendance",
    "Reports",
    "Settings"
  ];
</script>

<div class="layout">

<Sidebar
  active={active}
  onSelect={(menu) => active = menu}
/>

  <main class="content">

    {#if active === "Dashboard"}

      <Dashboard/>

    {:else if active === "Students"}

      <Students />

    {:else if active === "Attendance"}

      <Attendance/>

    {:else if active === "Reports"}

      <Reports/>

    {:else}

      <Settings/>

    {/if}

  </main>

</div>

<style>
.layout{
  display:flex;
  min-height:100vh;
  background:#F8F5F2;
}
.content{
  flex:1;
  padding:30px;
}
</style>