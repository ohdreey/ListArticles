<script setup>
const props = defineProps({
  infos : {
    type : Object,
  }

})
// console.log(infos.category)
</script>

<template>
  <div class="frontPageContainer" :style="{backgroundImage: `url(${infos.image})`}" >
    <div>
      <h3>
        <span>{{ infos.category.toUpperCase() }}</span>
        <span>{{ infos.subCategory.toUpperCase() }}</span>
      </h3>
    </div>
    <h1>{{ infos.title }}</h1>

  <p>{{ infos.teaser }}</p>
</div>



</template>

<style scoped>
.frontPageContainer{
  /* border: 1px solid #1613b6; */
  height: 550px;
  width: 1300px;
  display: flex;
  padding-left: 90px;
  padding-top: 90px;
  flex-direction: column;
  color: white;


}


h3>div:first-child{
  color: yellow;
}
h3{
  background-color: black;
  display: inline;
  width: 800px;
}

h3>:first-child{
  padding-right: 5px;
}
h3>:last-child{
  padding-right: 5px;
  font-weight: 300;
  letter-spacing: 0.3px;
}
h1{
  background-color: black;
  display: inline;
  width: 750px;

}

span {
  padding: 5px;
  background-color: black;
  white-space: pre-wrap;
}
p{
  background-color: rgba(0, 0, 0, 0.432);
  width: 800px;
  /* display: inline; */
}

.frontPageContainer>div:first-child{
  flex-direction: column;
  /* flex-wrap: nowrap; */
}

/* h3{
  background-color: rgb(0, 0, 0);
  display: inline;
} */

/* .frontPageContainer>div{
  background-color: rgb(0, 0, 0);

} */

</style>
