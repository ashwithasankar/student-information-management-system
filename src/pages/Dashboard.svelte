<script>
  const stats = [
    {
      title: "Total Students",
      value: 250,
      icon: "🎓"
    },
    {
      title: "Present Today",
      value: 220,
      icon: "✅"
    },
    {
      title: "Absent Today",
      value: 30,
      icon: "❌"
    },
    {
      title: "Departments",
      value: 5,
      icon: "🏫"
    }
  ];
</script>

<div class="dashboard">

    <h1>Dashboard</h1>

    <p>Welcome back, Admin 👋</p>

    <div class="cards">

        {#each stats as item}

        <div class="card">

            <div class="icon">
                {item.icon}
            </div>

            <h2>{item.value}</h2>

            <span>{item.title}</span>

        </div>

        {/each}

    </div>

</div>

<style>

.dashboard{

padding:20px;

}

.dashboard h1{

margin-bottom:5px;

color:#4E342E;

}

.dashboard p{

color:#777;

margin-bottom:30px;

}

.cards{

display:grid;

grid-template-columns:repeat(auto-fit,minmax(220px,1fr));

gap:20px;

}

.card{

background:white;

padding:25px;

border-radius:18px;

box-shadow:0 8px 20px rgba(0,0,0,.08);

text-align:center;

}

.icon{

font-size:35px;

margin-bottom:15px;

}

.card h2{

margin:0;

color:#8B5E3C;

}

.card span{

color:#777;

}

</style>