<script setup>

const props = defineProps ({
  articleInfos : {
    type : Object,
  }
})
</script>

<template>
  <div class="card">

  <img :src="articleInfos.image" :alt="title" />
  <div class="text">
    <h3> {{ articleInfos.category.toUpperCase() }}</h3>
    <h3>{{ articleInfos.subCategory.toUpperCase() }}</h3>
  </div>
    <h4>{{ articleInfos.title }}</h4>
    <p>{{ articleInfos.date }}</p>
</div>


  <!-- <img :src="frontPage.image" alt="none" /> -->

</template>

<style scoped>


.card{
  /* border: 1px solid #cbce12; */
  height: 480px;
  width: calc( (100% - 90px) /4);

}

.card img{
  height: 300px;
  width: 100%;
  object-fit: cover;
}

.text{
  display: flex;
  font-size: 12px;

}
.text>:first-child{
  background: linear-gradient(45deg, #be80ff, #6325ff);
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  padding-right:2px;
}
.text>:last-child{
  font-weight: 200;
  letter-spacing: 0.3px;

}
h4{
  margin: 2px O;

}
p{
  color: grey;
  font-weight: lighter;
  font-size: 12px;
}
</style>
