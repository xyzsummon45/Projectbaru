<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Edit Article</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding content-white">
      <ion-item>
        <ion-label position="stacked">Title</ion-label>
        <ion-input v-model="article.title"></ion-input>
      </ion-item>

      <ion-item>
        <ion-label position="stacked">Category</ion-label>
        <ion-input v-model="article.category"></ion-input>
      </ion-item>

      <ion-item>
        <ion-label position="stacked">Content</ion-label>
        <ion-textarea v-model="article.content"></ion-textarea>
      </ion-item>

      <div class="buttons">
        <ion-button color="success" @click="saveArticle('Publish')"
          >Publish</ion-button
        >
        <ion-button color="medium" @click="saveArticle('Draft')"
          >Draft</ion-button
        >
      </div>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import {
  IonPage,
  IonContent,
  IonInput,
  IonItem,
  IonTextarea,
  IonButton,
  IonHeader,
  IonToolbar,
  IonLabel,
} from "@ionic/vue";
import { defineComponent, ref, onMounted } from "vue";
import { useRoute, useRouter } from "vue-router";
import axios from "axios";

export default defineComponent({
  components: {
    IonPage,
    IonContent,
    IonInput,
    IonItem,
    IonTextarea,
    IonButton,
    IonHeader,
    IonToolbar,
    IonLabel,
  },
  setup() {
    const route = useRoute();
    const router = useRouter();
    const articleId = route.params.id as string;

    const article = ref({
      id: 0,
      title: "",
      content: "",
      category: "",
      status: "",
    });

    const fetchArticle = async () => {
      try {
        const res = await axios.get(
          `http://localhost:8080/article/${articleId}`
        );
        if (res.data && res.data.data) {
          article.value = { ...res.data.data };
        }
      } catch (err) {
        console.error("Failed to fetch article:", err);
        alert("Failed to load article data");
      }
    };

    const saveArticle = async (status: string) => {
      if (article.value.title.length < 20) {
        alert("Title is required and must be at least 20 words.");
        return;
      } else if (article.value.content.length < 200) {
        alert("Content is required and must be at least 200 words.");
        return;
      } else if (article.value.category.length < 3) {
        alert("Category is required and must be at least 3 words.");
        return;
      } else {
        try {
          await axios.put(`http://localhost:8080/article/${articleId}`, {
            title: article.value.title,
            content: article.value.content,
            category: article.value.category,
            status: status,
          });

          alert(`Article saved as ${status}`);
          router.push("/home");
        } catch (err) {
          console.error("Failed to save article:", err);
          alert("Failed to save article");
        }
      }
    };

    onMounted(fetchArticle);

    return { article, saveArticle };
  },
});
</script>

<style scoped>
.content-white {
  --background: #ffffff;
  color: #000000;
}

ion-item {
  --background: #ffffff;
  color: #000000;
}

ion-label {
  color: #000000;
}

ion-input,
ion-textarea {
  color: #000000;
  --placeholder-color: #666666;
}

.buttons {
  margin-top: 2rem;
  display: flex;
  justify-content: space-around;
}
</style>
