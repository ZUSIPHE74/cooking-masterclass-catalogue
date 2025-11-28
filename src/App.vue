<template>
  <div class="app">
    <header class="topbar">
      <div class="brand">Cooking Masterclass</div>
      <div class="wishlist">Wishlist: <strong>{{ wishlistCount }}</strong></div>
    </header>

    <main class="container">
      <section class="controls">
        <label>
          <input type="checkbox" v-model="showOnlyAvailable" /> Show available only
        </label>
        <div class="spacer"></div>
        <div class="legend">
          <span class="badge available">Available</span>
          <span class="badge sold">Sold Out</span>
        </div>
      </section>

      <section class="grid">
        <CourseCard
          v-for="course in filteredCourses"
          :key="course.id"
          :course="course"
          @toggle-save="toggleSave"
        />
      </section>

      <footer class="footer">
        <small>Copyright 2025 Cooking Masterclass Catalogue</small>
      </footer>
    </main>
  </div>
</template>
<script>

import CourseCard from './components/CourseCard.vue'

export default {
  name: 'App',
  components: { CourseCard },
  data() {
    return {
      showOnlyAvailable: false,
      courses: [
        {
          id: 1,
          title: 'Classic French Sauces',
          chef: 'Chef Amélie Durand',
          level: 'Intermediate',
          price: 45,
          soldOut: false,
          saved: false,
          image: 'https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=800&q=60'
        },
        {
          id: 2,
          title: 'Intro to Sourdough',
          chef: 'Chef Marcus N.',
          level: 'Beginner',
          price: 30,
          soldOut: false,
          saved: false,
          image: 'https://www.pantrymama.com/wp-content/uploads/2023/04/CINNAMON-SWIRL-SOURDOUGH-BREAD-3-1.jpg'
        },
        {
          id: 3,
          title: 'Vegan Pastry Mastery',
          chef: 'Chef Leila Gomez',
          level: 'Advanced',
          price: 60,
          soldOut: true,
          saved: false,
          image: 'https://i0.wp.com/bestofvegan.com/wp-content/uploads/2021/12/vegan-baklava.jpeg?resize=696%2C1043&ssl=1'
        },
        {
          id: 4,
          title: 'Seafood — Shellfish Techniques',
          chef: 'Chef Oliver Tan',
          level: 'Intermediate',
          price: 50,
          soldOut: false,
          saved: false,
          image: 'https://tse3.mm.bing.net/th/id/OIP.j5qZs-oes47GaCY5Txh9DQHaLH?rs=1&pid=ImgDetMain&o=7&rm=3'
        }
      ]
    }
  },
  computed: {
    wishlistCount() {
      return this.courses.filter(c => c.saved).length
    },
    filteredCourses() {
      return this.showOnlyAvailable ? this.courses.filter(c => !c.soldOut) : this.courses
    }
  },
  methods: {
    toggleSave(courseId) {
      const idx = this.courses.findIndex(c => c.id === courseId)
      if (idx !== -1) {
        // prevent saving sold out courses
        if (this.courses[idx].soldOut) return
        this.courses[idx].saved = !this.courses[idx].saved
      }
    }
  }
}
</script>
