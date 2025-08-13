<script setup>

</script>

<template>
<div class= "appHeader">
  <img src = "../assets/logo.svg" alt="Logo" />

  <nav>
    <p>SCIENCES <font-awesome-icon :icon="['fas' , 'angle-down']"/></p>
    <p>SANTE <font-awesome-icon :icon="['fas' , 'angle-down']"/></p>
    <p>TECH <font-awesome-icon :icon="['fas' , 'angle-down']"/></p>
    <p>MAISON <font-awesome-icon :icon="['fas' , 'angle-down']"/></p>
    <p>PLANETE <font-awesome-icon :icon="['fas' , 'angle-down']"/></p>
  </nav>

  <button>JE M'ABONNE</button>
</div>
</template>

<style scoped>

.appHeader{
  border: 1px solid #13b631;
  height: 60px;
  width: 100vw;
  background: linear-gradient(45deg,#be80ff,#6325ff);
  padding: 10px 100px;
  display: flex;
  justify-content:space-between;
  margin-bottom: 70px;
}

nav{
  display: flex;
  align-items: center;
  gap:30px;
  color: white;
  font-weight: 400;

  }

button{
  all: unset;
  background-color:#ffaf15;
  color: white;
  padding: 3px 15px;
  font-size: 12px;

}
</style>
