<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Add New Article</ion-title>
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

import { defineComponent, ref } from "vue";
import { useRouter } from "vue-router";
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
    const router = useRouter();

    const article = ref({
      title: "",
      content: "",
      category: "",
      status: "",
    });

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
          await axios.post(`http://localhost:8080/article`, {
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

    return { article, saveArticle };
  },
});
</script>

<style scoped>
/* Corrected styles using Ionic CSS Variables */
ion-content.content-white {
  --background: #ffffff;
}

ion-item {
  --background: #ffffff;
  --color: #000000;
  margin-bottom: 1rem;
}

ion-label {
  color: #000000;
}

ion-input,
ion-textarea {
  --color: #000000;
  --placeholder-color: #666666;
}

.buttons {
  display: flex;
  justify-content: space-around;
  margin-top: 2rem;
}
</style>
