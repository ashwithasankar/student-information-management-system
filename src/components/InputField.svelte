<script>
  export let label = "";
  export let type = "text";
  export let placeholder = "";
  export let value = "";
  export let error = "";
</script>

<div class="input-group">
  <label>{label}</label>

  <input
    type={type}
    placeholder={placeholder}
    bind:value
  />

  {#if error}
    <small>{error}</small>
  {/if}
</div>

<style>
.input-group{
  display:flex;
  flex-direction:column;
  gap:8px;
}

label{
  font-size:14px;
  font-weight:600;
  color:#5a4635;
}

input{
  padding:14px;
  border:1px solid #d8cfc5;
  border-radius:10px;
  font-size:15px;
  outline:none;
  transition:.3s;
}

input:focus{
  border-color:#8B5E3C;
}

small{
  color:#d32f2f;
  font-size:12px;
}
</style>