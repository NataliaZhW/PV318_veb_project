<script>
import{defineComponent, ref} from "vue";
import Modal from './components/Modal.vue'
export default defineComponent({
  components: {Modal},
  component: {Modal},
  props:{

  },
  setup(props,{emit}){
    const text = ref('');
    const isOpenModal = ref(false);
    const handleOpenModal = () => {
      isOpenModal.value = !isOpenModal.value;
    }

    return {text, isOpenModal, handleOpenModal}
  },
})
</script>

<template>
  <div class="page">
    <div class="page__header">
      <input
          type="text"
          v-model="text"
      >
      <img src="" alt="">
      header
    </div>
    <div class="page__content">
      content
      <button @click="handleOpenModal">Open modal</button>
    </div>
    <div class="page__footer">
    </div>
    <Modal :isOpen="isOpenModal">
      <template #close>
        <span @click="handleOpenModal">x</span>
      </template>
    </Modal>
  </div>
</template>

<style lang="scss">
@import url('https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100..900;1,100..900&display=swap');.page {
  clear: both;

  body {
    font-family: "Roboto", sans-serif;
  }

  &__header {

  }
}
</style>
