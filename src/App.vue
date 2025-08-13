<script setup>
import AppHeader from './components/AppHeader.vue'
import FrontPage from './components/FrontPage.vue'
import ArticleCard from './components/ArticleCard.vue'
import FooterContainer from './components/FooterContainer.vue'
import data from './assets/articleInfos.json'
// import {props} from 'vue'
// import {article2} from './assets/articles2.json'
// console.log(frontPage)
</script>

<template>
  <header>
<AppHeader />
  </header>

  <main>
    <FrontPage :infos="data.frontPage"/>
    <div class="container">
      <ArticleCard v-for="articleInfos in data.articlesList" :key="articleInfos.id" :articleInfos="articleInfos" />
      </div>
    <FooterContainer />
  </main>
</template>

<style scoped>

main{
  display: flex;
  flex-direction: column;
  align-items: center;

}

.container {
  /* margin: 0 auto; */
  /* border: 1px solid blue; */
  display: flex;
  flex-wrap: wrap;
  margin: 70px 80px;
  gap: 30px;
}
</style>
