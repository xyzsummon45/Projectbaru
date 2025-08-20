<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title class="title-center">All Posts</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-button @click="goToAddPost">Add New Data</ion-button>
    <ion-button @click="goToPreview">Preview</ion-button>

    <ion-content class="ion-padding content-white">
      <ion-segment :value="activeTab" @ionChange="onTabChange">
        <ion-segment-button
          v-for="tab in tabs"
          :key="tab.status"
          :value="tab.status"
        >
          {{ tab.name }}
        </ion-segment-button>
      </ion-segment>

      <ion-grid>
        <ion-row class="table-header">
          <ion-col style="color: black" size="6"
            ><strong>Title</strong></ion-col
          >
          <ion-col style="color: black" size="3"
            ><strong>Category</strong></ion-col
          >
          <ion-col style="color: black" size="3"
            ><strong>Action</strong></ion-col
          >
        </ion-row>

        <ion-row v-for="post in posts" :key="post.id" class="table-row">
          <ion-col size="6">{{ post.title }}</ion-col>
          <ion-col size="3">{{ post.category }}</ion-col>
          <ion-col size="3">
            <ion-button fill="clear" size="small" @click="editPost(post.id)">
              ✏️
            </ion-button>
            <ion-button
              fill="clear"
              size="small"
              color="danger"
              @click="trashPost(post.id)"
            >
              🗑️
            </ion-button>
          </ion-col>
        </ion-row>
      </ion-grid>

      <div class="pagination">
        <ion-button @click="prevPage" :disabled="page === 1">Prev</ion-button>
        <span>Page {{ page }}</span>
        <ion-button @click="nextPage" :disabled="posts.length < limit"
          >Next</ion-button
        >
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
  IonSegment,
  IonSegmentButton,
  IonGrid,
  IonRow,
  IonCol,
  IonButton,
} from "@ionic/vue";
import { useRoute, useRouter } from "vue-router";
import axios from "axios";
import { ref, onMounted, defineComponent, watch } from "vue";

export default {
  name: "AllPosts",
  components: {
    IonPage,
    IonHeader,
    IonToolbar,
    IonTitle,
    IonContent,
    IonSegment,
    IonSegmentButton,
    IonGrid,
    IonRow,
    IonCol,
    IonButton,
  },
  setup() {
    const route = useRoute();
    const router = useRouter();
    const tabs = [
      { name: "Publish", status: "Publish" },
      { name: "Draft", status: "Draft" },
      { name: "Thrash", status: "Thrash" },
    ];

    const activeTab = ref("Publish");
    const posts = ref([]);
    const limit = 10;
    const page = ref(1);

    const fetchPosts = async () => {
      try {
        const offset = (page.value - 1) * limit;
        const res = await axios.get(
          `http://localhost:8080/article/${activeTab.value}/${limit}/${offset}`
        );
        posts.value = res.data.data;
      } catch (err) {
        console.error(err);
      }
    };

    const goToAddPost = () => {
      router.push(`/add-post`);
    };

    const goToPreview = () => {
      router.push(`/preview`);
    };

    const onTabChange = (event: CustomEvent) => {
      const value = event.detail.value;
      activeTab.value = value;
      page.value = 1;
      fetchPosts();
    };

    const editPost = (id: number) => {
      router.push(`/edit-post/${id}`);
    };

    const trashPost = async (id: number) => {
      try {
        const confirmDelete = confirm(
          "Are you sure you want to move this post to Trash?"
        );
        if (!confirmDelete) return;

        // Hit the PUT endpoint to move to trash
        await axios.put(`http://localhost:8080/article-tothrash/${id}`);
        alert("Post moved to Trash successfully");

        // Refresh the posts list
        fetchPosts();
      } catch (err) {
        console.error("Failed to move post to Trash:", err);
        alert("Failed to move post to Trash");
      }
    };

    const nextPage = () => {
      page.value++;
      fetchPosts();
    };
    const prevPage = () => {
      if (page.value > 1) page.value--;
      fetchPosts();
    };

    onMounted(fetchPosts);
    watch(page, fetchPosts);

    return {
      tabs,
      activeTab,
      posts,
      page,
      limit,
      onTabChange,
      editPost,
      trashPost,
      nextPage,
      prevPage,
      goToAddPost,
      goToPreview,
    };
  },
};
</script>

<style scoped>
.add-btn,
.preview-btn {
  width: 25%;
}

/* Add some padding from edges */
.add-btn {
  margin-left: auto; /* push to right */
}
.preview-btn {
  margin-right: auto; /* push to left */
}

.content-white {
  --background: #ffffff;
  color: #000000;
}

.title-center {
  text-align: center;
}

.table-header {
  background-color: #f5f5f5;
  font-weight: bold;
  padding: 0.5rem 0;
}

.table-row {
  border-bottom: 1px solid #ccc;
  padding: 0.5rem 0;
  color: #000000;
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 1.5rem;
  gap: 1rem;
  color: #000000;
}

ion-segment {
  margin-bottom: 1rem;
  --background: #e0e0e0;
  color: #000000;
}

ion-segment-button {
  color: #000000;
}

ion-segment-button[aria-checked="true"] {
  --background: #007bff;
  color: white;
}
</style>
