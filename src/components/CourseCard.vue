<template>
  <article class="card">
    <div class="card-media">
      <img :src="course.image" :alt="course.title" />
      <div v-if="course.soldOut" class="overlay">Sold Out</div>
    </div>
    <div class="card-body">
      <h3 class="title">{{ course.title }}</h3>
      <p class="chef">{{ course.chef }} · <span class="level">{{ course.level }}</span></p>
      <p class="price">{{ formatPrice(course.price) }}</p>
      <div class="actions">
        <button
          class="btn save"
          :class="{ saved: course.saved }"
          @click="onSave"
          :disabled="course.soldOut"
        >
          <span v-if="course.saved">Saved ✓</span>
          <span v-else>Save</span>
        </button>
        <button class="btn details" @click="showDetails">Details</button>
      </div>
    </div>
  </article>
</template>

<script>
export default {
  name: 'CourseCard',
  props: {
    course: { type: Object, required: true }
  },
  methods: {
    onSave() {
      this.$emit('toggle-save', this.course.id)
    },
    showDetails() {
      // lightweight details modal replacement — alert (keeps prototype simple)
      alert(`${this.course.title}\nChef: ${this.course.chef}\nLevel: ${this.course.level}\nPrice: $${this.course.price}`)
    },
    formatPrice(amount) {
      return new Intl.NumberFormat(undefined, { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(amount)
    }
  }
}
</script>
