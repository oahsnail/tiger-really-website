<template>
    <div style="width: 30vw; min-width: 280px; margin: 0 auto; color: white;">
        <form class="mailing-list-form" novalidate @submit.prevent="handleSubmit">
            <small>Hear rumors and learn secrets (join our mailing list!)</small>
            <div class="mailing-list-row">
                <div class="mailing-list-field">
                    <input v-model.trim="email" type="email" name="fields[email]" autocomplete="email"
                        aria-label="Email address" placeholder="Email Address" required :disabled="isSubmitting">
                </div>
                <input type="submit" class="button" :value="isSubmitting ? 'Joining...' : 'Subscribe'"
                    :disabled="isSubmitting">
            </div>
            <div v-if="errorMessage" class="response" role="alert" style="color: red;">{{ errorMessage }}</div>
            <div v-if="successMessage" class="response" role="status" style="color: green;">{{ successMessage }}</div>
            <div aria-hidden="true" style="position: absolute; left: -5000px;">
                <input v-model="honeypot" type="text" name="website" tabindex="-1" autocomplete="off">
            </div>
        </form>
    </div>
</template>

<script>
import '../css/mailing-list-form.css';

const MAILERLITE_FORM_URL = 'https://assets.mailerlite.com/jsonp/2868350/forms/206851842084177533';
const SIGNUP_SOURCE = 'Embed Form';
const GENERIC_ERROR = 'Something went wrong. Please try again in a moment.';

export default {
    name: 'MailingListForm',
    data() {
        return {
            email: '',
            honeypot: '',
            isSubmitting: false,
            errorMessage: '',
            successMessage: ''
        }
    },
    mounted() {
        // Counts a form view in MailerLite's form analytics, like the official embed does.
        fetch(`${MAILERLITE_FORM_URL}/takel`).catch(() => {});
    },
    methods: {
        validateEmail(email) {
            return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
        },
        firstFieldError(result) {
            const fieldErrors = Object.values(result?.errors?.fields ?? {}).flat();
            return fieldErrors[0] || GENERIC_ERROR;
        },
        async handleSubmit() {
            this.errorMessage = '';
            this.successMessage = '';
            if (!this.validateEmail(this.email)) {
                this.errorMessage = 'Please enter a valid email address.';
                return;
            }
            if (this.honeypot) {
                this.successMessage = 'Thanks for joining! You\'re on the list.';
                return;
            }

            const body = new FormData();
            body.append('fields[email]', this.email);
            body.append('fields[signup_source]', SIGNUP_SOURCE);
            body.append('ml-submit', '1');
            body.append('anticsrf', 'true');

            this.isSubmitting = true;
            try {
                const response = await fetch(`${MAILERLITE_FORM_URL}/subscribe`, { method: 'POST', body });
                const result = await response.json();
                if (result.success) {
                    this.successMessage = 'Thanks for joining! You\'re on the list.';
                    this.email = '';
                } else {
                    this.errorMessage = this.firstFieldError(result);
                }
            } catch {
                this.errorMessage = GENERIC_ERROR;
            } finally {
                this.isSubmitting = false;
            }
        }
    }
}
</script>
