<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title class="title-center">Published Articles</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-button @click="goToHome">BACK TO HOME</ion-button>

    <ion-content class="content-white ion-padding">
      <ion-grid>
        <ion-row v-for="article in articles" :key="article.id">
          <ion-col size="12">
            <ion-card class="card-white">
              <ion-card-header>
                <ion-card-title>{{ article.title }}</ion-card-title>
                <ion-card-subtitle>{{ article.category }}</ion-card-subtitle>
              </ion-card-header>
              <ion-card-content>
                {{ article.content }}
              </ion-card-content>
            </ion-card>
          </ion-col>
        </ion-row>
      </ion-grid>

      <!-- Pagination -->
      <div class="pagination">
        <ion-button @click="prevPage" :disabled="page === 1">Prev</ion-button>
        <span>Page {{ page }}</span>
        <ion-button @click="nextPage" :disabled="articles.length < limit">
          Next
        </ion-button>
      </div>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonGrid,
  IonRow,
  IonCol,
  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardSubtitle,
  IonCardContent,
  IonButton,
} from "@ionic/vue";

import { useRoute, useRouter } from "vue-router";
import axios from "axios";
import { ref, onMounted, defineComponent, watch } from "vue";

export default {
  name: "Preview",
  components: {
    IonPage,
    IonHeader,
    IonToolbar,
    IonTitle,
    IonContent,
    IonGrid,
    IonRow,
    IonCol,
    IonCard,
    IonCardHeader,
    IonCardTitle,
    IonCardSubtitle,
    IonCardContent,
    IonButton,
  },

  setup() {
    const route = useRoute();
    const router = useRouter();
    const articles = ref([]);
    const page = ref(1);
    const limit = 10;

    const goToHome = () => {
      router.push(`/home`);
    };

    const fetchArticles = async () => {
      try {
        const offset = (page.value - 1) * limit;
        const res = await axios.get(
          `http://localhost:8080/article/Publish/${limit}/${offset}`
        );
        articles.value = res.data.data;
      } catch (err) {
        console.error("Failed to fetch articles:", err);
      }
    };

    const nextPage = () => page.value++;
    const prevPage = () => {
      if (page.value > 1) page.value--;
    };

    onMounted(fetchArticles);
    watch(page, fetchArticles);

    return { articles, page, limit, nextPage, prevPage, goToHome };
  },
};
</script>

<style scoped>
/* Page and content background white, text black */
.content-white {
  --background: #ffffff;
  color: #000000;
}

/* Cards white background and black text */
.card-white {
  --background: #ffffff;
  color: #000000;
}

/* Card title and subtitle black */
ion-card-title,
ion-card-subtitle,
ion-card-content {
  color: #000000;
}

.title-center {
  text-align: center;
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 1rem;
  gap: 1rem;
  color: #000000;
}

/* Override Ionic button text color */
ion-button {
  color: #000000;
}
</style>
