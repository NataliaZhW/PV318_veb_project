<script>
import { defineComponent, handleError, ref } from "vue";

export default defineComponent({
    props: {
        isOpen: {
            type: Boolean,
            default: false,
        }
    },
    setup(props, { emit }) {

        const name = ref('');
        const phone = ref('');
        const errors = ref('');
        const fieldValidation = () => {
            errors.value = '';
            if (name.value?.length <= 1) {
                errors.value = 'Укажите ваше имя'
            }
            if (phone.value?.length <= 1) {
                errors.value = 'Укажите ваш телефон'
            }
        };
        const handleSubmit = (e) => {
            e.preventDefault();
            fieldValidation();

            const date = {
                name: name.value,
                phone: phone.value
            }

            if (!errors.value) {
                const url = 'http://localhost:3000/posts/123';
                fetch(url, {
                    headers: {
                        "Content-Type": "application/json",
                    },
                    method: 'POST',
                    body: JSON.stringify(date)
                })
            }
        }
        return { handleSubmit, name, phone, errors }
    },
})
</script>

<template>
    <div class="modal" v-if="isOpen">
        <div class="modal__close">
            <slot name="close">

            </slot>
        </div>
        <div class="modal__wrapper">
            <div class="modal_header">
                <h4 class="modal_header-title">
                    Форма заявки 👏
                </h4>
                <p class="modal__header-description">
                    Today is a new day. It's your day. You shape it.
                    Sign in to start managing your projects.
                </p>
            </div>
            <div class="modal__content">
                <form class="modal__form" @submit="handleSubmit">
                    <div class="modal__form-input-row">
                        <label for="fio" class="modal__form-input-label">ФИО</label>
                        <input id="fio" name="name" class="modal__form-input" placeholder="Иван Иванович Петров"
                            type="text" @click="() => { errors.value = '' }" v-model="name">
                    </div>
                    <div class="modal__form-input-row">
                        <label for="phone" class="modal__form-input-label">Телефон</label>
                        <input id="phone" name="phone" class="modal__form-input" placeholder="+7(*) *** ** **"
                            type="number" @click="() => { errors.value = '' }" v-model="phone">
                    </div>
                    <div class="modal__form-input-row">
                        <button class="modal__form-button" type="submit"> Позвоните мне </button>
                    </div>
                </form>
                <span v-if="errors" class="modal__errors">
                    {{ errors }}
                </span>
            </div>
        </div>
    </div>
</template>

<style lang="scss" scoped>
.modal {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    background-color: #00000076;
    width: 100%;
    height: 100%;
    color: #000000;
    display: flex;
    justify-content: center;
    align-items: center;

    &__wrapper {
        background-color: #ffffff;
        padding: 64px;
        border-radius: 12px;
        max-width: 521px;

    }

    &__header {}

    &__header-title {
        font-size: 36px;

    }

    &__header-description {
        font-size: 20px;
    }

    &__content {}

    &__form {
        display: flex;
        flex-flow: column;
        gap: 24px;
    }

    &__form-input-row {
        padding: 16px;
        background-color: #F7FBFF;
        border: 1px solid #D4D7E3;
        border-radius: 12px;
    }

    &__form-input-row {
        display: flex;
        flex-flow: column;
        gap: 8px;
    }

    &__form-button {
        font-size: 20px;
        padding: 16px;
        width: 100%;
        background-color: #16203A;
        color: #ffffff;
        border-radius: 12px;
        border: 0;
    }

    &__close {
        position: absolute;
        right: 16px;
        top: 16px;
        color: #ffffff;
    }

    &__form-input-label {}

    &__errors {
        color: red;
    }
}
</style>
