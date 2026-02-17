<template>
    <div>
        <div class="pb-6">
            <v-row align="center" class="gap-2">
                <v-text-field label="Generated ID" :model-value="generatedId" color="primary" readonly hide-details
                    variant="filled"
                    style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, monospace; font-weight:600; letter-spacing:0.12em">
                    <template #append-inner>
                        <v-tooltip text="Copy to clipboard">
                            <template v-slot:activator="{ props }">
                                <v-btn icon size="small" v-bind="props" variant="text" @click="copyId" class="copy-btn"
                                    :aria-label="copied ? 'Copied' : 'Copy to clipboard'">
                                    <v-icon v-if="!copied" size="18">mdi-content-copy</v-icon>
                                    <v-icon v-else size="18">mdi-check</v-icon>
                                </v-btn>
                            </template>
                        </v-tooltip>
                    </template>
                </v-text-field>
                <v-tooltip text="Generate New">
                    <template v-slot:activator="{ props }">
                        <v-btn v-bind="props" :loading="isLoading" icon="mdi-refresh" variant="tonal"
                            @click="regenerate" aria-label="Regenerate ID">
                        </v-btn>
                    </template>
                </v-tooltip>

            </v-row>

            <v-snackbar v-model="snackbar" timeout="1800" location="bottom">
                {{ snackbarMessage }}
            </v-snackbar>
        </div>
        <v-card elevation="0" class="m3-outlined-card rounded-lg border">
            <v-card-item class="border-b">
                <span class="text-uppercase text-label-small" style="letter-spacing:0.12em">Parameters</span>
            </v-card-item>
            <v-card-text class="pa-4">
                <v-slider max="12" min="4" step="1" show-ticks v-model="length" label="ID Length" thumb-label hide-details>
                    <template #append>
                        <v-text-field v-model.number="length" density="comfortable" style="width: 96px" type="number"
                            variant="outlined" :rules="[(v) => (v && v >= 4 && v <= 12) || 'Length must be within 4-12']"
                            hide-details></v-text-field>
                    </template>
                </v-slider>
            </v-card-text>
        </v-card>
    </div>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue';

let length = ref(8);
let isLoading = ref(false);
let generatedId = ref('');
let copied = ref(false);
let snackbar = ref(false);
let snackbarMessage = ref('');

async function makeId(len: number): Promise<string> {
    if (len < 4 || len > 12) {
        return 'Length must be between 4 and 12';
    }

    isLoading.value = true;
    await new Promise(resolve => setTimeout(resolve, 350));

    const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
    const bytes = new Uint8Array(len);
    crypto.getRandomValues(bytes);
    let id = '';
    for (let i = 0; i < len; i++) {
        const byte = bytes[i];
        id += chars[byte % chars.length];
    }

    setTimeout(() => (isLoading.value = false), 600);
    return id;
}

async function regenerate() {
    generatedId.value = await makeId(length.value);
}

async function copyId() {
    try {
        await navigator.clipboard.writeText(generatedId.value || '');
        copied.value = true;
        snackbarMessage.value = 'Copied to clipboard';
        snackbar.value = true;
        setTimeout(() => (copied.value = false), 1800);
    } catch (e) {
        snackbarMessage.value = 'Unable to copy';
        snackbar.value = true;
    }
}

watch(length, async (newLength) => {
    generatedId.value = await makeId(newLength);
}, { immediate: true });
</script>

<style scoped>
.m3-outlined-card {

    /* Use theme RGB var when available, fallback to a subtle gray */
    /* border: 1px solid rgba(var(--v-theme-primary, 0 0 0), 0.08); */
}
</style>