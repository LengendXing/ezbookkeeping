<template>
    <f7-sheet swipe-to-close swipe-handler=".swipe-handler" style="height:auto"
              :opened="show" @sheet:open="onSheetOpen" @sheet:closed="onSheetClosed">
        <f7-toolbar class="toolbar-with-swipe-handler">
            <div class="swipe-handler"></div>
            <div class="left">
                <f7-link icon-f7="xmark" :class="{ 'disabled': loading || recognizing }"
                         @click="cancel"></f7-link>
            </div>
            <div class="right">
                <f7-button round fill icon-f7="checkmark_alt"
                           :class="{ 'disabled': loading || recognizing || !textInput.trim() }"
                           @click="confirm"></f7-button>
            </div>
        </f7-toolbar>
        <f7-page-content class="no-margin-vertical no-padding-vertical">
            <div class="voice-container padding">
                <div class="margin-bottom">
                    <f7-list form>
                        <f7-list-input
                            type="textarea"
                            :placeholder="tt('Describe your transaction, e.g. Spent 35 yuan on lunch today at noon')"
                            :label="tt('Transaction Description')"
                            :value="textInput"
                            @input="textInput = $event.target.value"
                            :disabled="loading || recognizing"
                            resizable
                            clear-button
                            outline
                        ></f7-list-input>
                    </f7-list>
                </div>
                <div class="display-flex justify-content-center padding">
                    <f7-button
                        :icon-f7="isListening ? 'mic_fill' : 'mic'"
                        :round="true"
                        :fill="true"
                        :large="true"
                        :color="isListening ? 'red' : 'blue'"
                        :disabled="loading || recognizing || !speechSupported"
                        @click="toggleListening"
                    ></f7-button>
                </div>
                <div class="text-align-center">
                    <span v-if="isListening" class="text-color-primary">{{ tt('Listening...') }}</span>
                    <span v-else-if="!speechSupported" class="text-color-gray">{{ tt('Speech recognition not supported in this browser') }}</span>
                    <span v-else class="text-color-gray">{{ tt('Tap the microphone and speak') }}</span>
                </div>
            </div>
        </f7-page-content>
    </f7-sheet>
</template>


<script setup lang="ts">
import { ref } from 'vue';

import { useI18n } from '@/locales/helpers.ts';
import { useI18nUIComponents, closeAllDialog } from '@/lib/ui/mobile.ts';

import { useTransactionsStore } from '@/stores/transaction.ts';

import type { RecognizedReceiptImageResponse } from '@/models/large_language_model.ts';

import { generateRandomUUID } from '@/lib/misc.ts';
import logger from '@/lib/logger.ts';

defineProps<{
    show: boolean;
}>();

const emit = defineEmits<{
    (e: 'update:show', value: boolean): void;
    (e: 'recognition:change', value: RecognizedReceiptImageResponse): void;
}>();

const { tt } = useI18n();
const { showCancelableLoading, showToast } = useI18nUIComponents();

const transactionsStore = useTransactionsStore();

const loading = ref<boolean>(false);
const recognizing = ref<boolean>(false);
const cancelRecognizingUuid = ref<string | undefined>(undefined);
const textInput = ref<string>('');
const isListening = ref<boolean>(false);

const SpeechRecognition = (window as any).SpeechRecognition || (window as any).webkitSpeechRecognition;
const speechSupported = ref<boolean>(!!SpeechRecognition);

let recognition: any = null;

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
            showToast('Speech recognition failed: ' + event.error);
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

function confirm(): void {
    if (loading.value || recognizing.value || !textInput.value.trim()) {
        return;
    }

    cancelRecognizingUuid.value = generateRandomUUID();
    recognizing.value = true;
    showCancelableLoading('Recognizing', 'AI can make mistakes. Check important info.', 'Cancel Recognition', cancelRecognize);

    transactionsStore.parseVoiceText({
        text: textInput.value.trim(),
        cancelableUuid: cancelRecognizingUuid.value
    }).then(response => {
        recognizing.value = false;
        cancelRecognizingUuid.value = undefined;
        closeAllDialog();
        emit('update:show', false);
        emit('recognition:change', response);
    }).catch(error => {
        if (error.canceled) {
            return;
        }

        recognizing.value = false;
        cancelRecognizingUuid.value = undefined;
        closeAllDialog();

        if (!error.processed) {
            showToast(error.message || error);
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
    closeAllDialog();

    showToast('User Canceled');
}

function cancel(): void {
    close();
}

function close(): void {
    emit('update:show', false);
    loading.value = false;
    recognizing.value = false;
    cancelRecognizingUuid.value = undefined;
    textInput.value = '';
    stopListening();
}

function onSheetOpen(): void {
    loading.value = false;
    recognizing.value = false;
    cancelRecognizingUuid.value = undefined;
    textInput.value = '';
    isListening.value = false;
}

function onSheetClosed(): void {
    close();
}
</script>

<style>
.voice-container {
    min-height: 300px;
}
</style>
