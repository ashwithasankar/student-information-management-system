<script>
  export let text = "";
</script>

<button on:click>
  {text}
</button>

<style>
button{
    width:100%;
    padding:14px;
    background:#8B5E3C;
    color:white;
    border:none;
    border-radius:10px;
    cursor:pointer;
    font-size:16px;
    font-weight:600;
}

button:hover{
    background:#6F4E37;
}
</style>