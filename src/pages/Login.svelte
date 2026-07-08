<script>
  import InputField from "../components/InputField.svelte";
  import Button from "../components/Button.svelte";
import Home from "./Home.svelte";

let loggedIn = false;
  let email = "";
  let password = "";

  let emailError = "";
  let passwordError = "";

  let showPassword = false;

  function validate() {
    emailError = "";
    passwordError = "";

    let isValid = true;

    if (email.trim() === "") {
      emailError = "Email is required";
      isValid = false;
    } else {
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

      if (!emailRegex.test(email)) {
        emailError = "Enter a valid email";
        isValid = false;
      }
    }

    if (password.trim() === "") {
      passwordError = "Password is required";
      isValid = false;
    } else if (password.length < 8) {
      passwordError = "Password must contain at least 8 characters";
      isValid = false;
    }

    if (isValid) {
      loggedIn = true;
    }
  }
</script>
{#if loggedIn}

<Home/>

{:else}
<div class="container">

  <div class="login-card">

    <div class="logo">
      🎓
    </div>

    <h1>SIMS</h1>

    <p class="subtitle">
      Student Information Management System
    </p>

    <InputField
      label="Email"
      type="email"
      placeholder="Enter your Email"
      bind:value={email}
      error={emailError}
    />

    <div class="password-box">

      <InputField
        label="Password"
        type={showPassword ? "text" : "password"}
        placeholder="Enter your Password"
        bind:value={password}
        error={passwordError}
      />

      <button
        class="eye"
        on:click={() => showPassword = !showPassword}
      >
        {showPassword ? "🙈" : "👁️"}
      </button>

    </div>

    <Button
      text="Login"
      on:click={validate}
    />

  </div>

</div>

<style>

:global(body){
    margin:0;
    background:#F8F5F2;
    font-family:Segoe UI,sans-serif;
}

.container{
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
}

.login-card{

    width:380px;

    background:white;

    padding:35px;

    border-radius:20px;

    box-shadow:0 10px 30px rgba(0,0,0,.08);

    display:flex;

    flex-direction:column;

    gap:18px;
}

.logo{

    width:80px;

    height:80px;

    border-radius:50%;

    background:#8B5E3C;

    color:white;

    display:flex;

    justify-content:center;

    align-items:center;

    font-size:34px;

    margin:auto;
}

h1{

    margin:0;

    text-align:center;

    color:#4E342E;
}

.subtitle{

    text-align:center;

    color:#777;

    margin-bottom:5px;
}

.password-box{

    position:relative;
}

.eye{

    position:absolute;

    right:10px;

    top:38px;

    border:none;

    background:none;

    cursor:pointer;

    font-size:18px;
}

</style>
{/if}