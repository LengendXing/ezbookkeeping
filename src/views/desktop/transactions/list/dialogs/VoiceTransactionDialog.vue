<template>
    <v-dialog width="800" :persistent="loading || recognizing" v-model="showState">
        <v-card class="pa-sm-1 pa-md-2">
            <template #title>
                <h4 class="text-h4">{{ tt('Voice Bookkeeping') }}</h4>
            </template>

            <v-card-text class="d-flex flex-column flex-grow-1 overflow-y-auto" style="min-height: 320px">
                <div class="d-flex flex-column gap-4 w-100">
                    <v-textarea
                        v-model="textInput"
                        :label="tt('Describe your transaction')"
                        :placeholder="tt('e.g. Spent 35 yuan on lunch today at noon')"
                        :disabled="loading || recognizing"
                        rows="4"
                        auto-grow
                        variant="outlined"
                        hide-details
                    ></v-textarea>

                    <div class="d-flex justify-center align-center gap-4">
                        <v-btn
                            :icon="isListening ? 'mdi-microphone' : 'mdi-microphone-outline'"
                            :color="isListening ? 'error' : 'primary'"
                            size="x-large"
                            :disabled="loading || recognizing || !speechSupported"
                            @click="toggleListening"
                        >
                        </v-btn>
                        <span v-if="isListening" class="text-body-1 text-primary font-weight-medium">
                            {{ tt('Listening...') }}
                        </span>
                        <span v-else-if="!speechSupported" class="text-body-2 text-warning">
                            {{ tt('Speech recognition not supported in this browser') }}
                        </span>
                    </div>
                </div>
            </v-card-text>

            <v-card-text>
                <div class="w-100 d-flex justify-center flex-wrap mt-sm-1 mt-md-2 gap-4">
                    <v-btn :disabled="loading || recognizing || !textInput.trim()" @click="recognize">
                        {{ tt('Recognize') }}
                        <v-progress-circular indeterminate size="22" class="ms-2" v-if="recognizing"></v-progress-circular>
                    </v-btn>
                    <v-btn color="secondary" variant="tonal" :disabled="loading"
                           @click="cancelRecognize" v-if="recognizing && cancelRecognizingUuid">{{ tt('Cancel Recognition') }}</v-btn>
                    <v-btn color="secondary" variant="tonal" :disabled="loading || recognizing"
                           @click="cancel" v-if="!recognizing || !cancelRecognizingUuid">{{ tt('Cancel') }}</v-btn>
                </div>
            </v-card-text>
        </v-card>
    </v-dialog>

    <snack-bar ref="snackbar" />
</template>

<script setup lang="ts">
import SnackBar from '@/components/desktop/SnackBar.vue';

import { ref, useTemplateRef, onUnmounted } from 'vue';

import { useI18n } from '@/locales/helpers.ts';

import { useTransactionsStore } from '@/stores/transaction.ts';

import type { RecognizedReceiptImageResponse } from '@/models/large_language_model.ts';

import { generateRandomUUID } from '@/lib/misc.ts';
import logger from '@/lib/logger.ts';

type SnackBarType = InstanceType<typeof SnackBar>;

const { tt } = useI18n();

const transactionsStore = useTransactionsStore();

const snackbar = useTemplateRef<SnackBarType>('snackbar');

let resolveFunc: ((response: RecognizedReceiptImageResponse) => void) | null = null;
let rejectFunc: ((reason?: unknown) => void) | null = null;

const showState = ref<boolean>(false);
const loading = ref<boolean>(false);
const recognizing = ref<boolean>(false);
const cancelRecognizingUuid = ref<string | undefined>(undefined);
const textInput = ref<string>('');
const isListening = ref<boolean>(false);

const SpeechRecognition = (window as any).SpeechRecognition || (window as any).webkitSpeechRecognition;
const speechSupported = ref<boolean>(!!SpeechRecognition);

let recognition: any = null;

function open(): Promise<RecognizedReceiptImageResponse> {
    showState.value = true;
    loading.value = false;
    recognizing.value = false;
    cancelRecognizingUuid.value = undefined;
    textInput.value = '';
    isListening.value = false;

    return new Promise((resolve, reject) => {
        resolveFunc = resolve;
        rejectFunc = reject;
    });
}

function toggleListening(): void {
    if (isListening.value) {
        stopListening();
    } else {
        startListening();
    }
}

function startListening(): void {
    if (!SpeechRecognition) {
        return;
    }

    recognition = new SpeechRecognition();
    recognition.continuous = false;
    recognition.interimResults = false;
    recognition.lang = 'zh-CN';

    recognition.onresult = (event: any) => {
        const transcript = event.results[0][0].transcript;

        if (textInput.value) {
            textInput.value += ' ' + transcript;
        } else {
            textInput.value = transcript;
        }

        isListening.value = false;
    };

    recognition.onerror = (event: any) => {
        logger.error('Speech recognition error', event.error);
        isListening.value = false;

        if (event.error !== 'aborted') {
            snackbar.value?.showError('Speech recognition failed: ' + event.error);
        }
    };

    recognition.onend = () => {
        isListening.value = false;
    };

    isListening.value = true;
    recognition.start();
}

function stopListening(): void {
    if (recognition) {
        recognition.stop();
        recognition = null;
    }

    isListening.value = false;
}

function recognize(): void {
    if (loading.value || recognizing.value || !textInput.value.trim()) {
        return;
    }

    cancelRecognizingUuid.value = generateRandomUUID();
    recognizing.value = true;

    transactionsStore.parseVoiceText({
        text: textInput.value.trim(),
        cancelableUuid: cancelRecognizingUuid.value
    }).then(response => {
        resolveFunc?.(response);
        showState.value = false;
        recognizing.value = false;
        cancelRecognizingUuid.value = undefined;
    }).catch(error => {
        if (error.canceled) {
            return;
        }

        recognizing.value = false;
        cancelRecognizingUuid.value = undefined;

        if (!error.processed) {
            snackbar.value?.showError(error);
        }
    });
}

function cancelRecognize(): void {
    if (!cancelRecognizingUuid.value) {
        return;
    }

    transactionsStore.cancelParseVoiceText(cancelRecognizingUuid.value);
    recognizing.value = false;
    cancelRecognizingUuid.value = undefined;

    snackbar.value?.showMessage('User Canceled');
}

function cancel(): void {
    rejectFunc?.();
    showState.value = false;
    loading.value = false;
    recognizing.value = false;
    cancelRecognizingUuid.value = undefined;
    textInput.value = '';
    stopListening();
}

onUnmounted(() => {
    stopListening();
});

defineExpose({
    open
});
</script>
