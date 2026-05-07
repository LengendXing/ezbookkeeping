<template>
    <f7-page @page:afterin="onPageAfterIn">
        <f7-navbar :class="{ 'disabled': loading }" :back-link="tt('Back')" :title="tt('Import Transactions')"></f7-navbar>

        <f7-list strong inset dividers class="margin-vertical skeleton-text" v-if="loading">
            <f7-list-item title="Select File" after="file.csv"></f7-list-item>
            <f7-list-item title="File Type" after="Alipay (App)"></f7-list-item>
            <f7-list-item title="Parsed Transactions" after="0"></f7-list-item>
        </f7-list>

        <template v-if="!loading && !parsedItems">
            <f7-list strong inset dividers class="margin-vertical">
                <f7-list-item :title="selectedFileName || tt('Select File')"
                              :after="selectedFileName ? '' : undefined"
                              link="#" no-chevron
                              @click="triggerFilePicker">
                    <template #media v-if="!selectedFileName">
                        <f7-icon f7="doc_badge_plus"></f7-icon>
                    </template>
                    <template #media v-else>
                        <f7-icon f7="doc_fill"></f7-icon>
                    </template>
                    <template #footer v-if="detectedEncoding">
                        <span>{{ tt('Detected Encoding') }}: {{ detectedEncoding }}</span>
                    </template>
                </f7-list-item>
            </f7-list>

            <f7-block-title>{{ tt('Select File Type') }}</f7-block-title>
            <f7-list strong inset dividers class="margin-vertical">
                <f7-list-item v-for="fileType in fileTypeOptions"
                              :key="fileType.type"
                              :title="fileType.name"
                              radio radio-icon="start"
                              :checked="selectedFileType === fileType.type"
                              @change="selectedFileType = fileType.type">
                </f7-list-item>
            </f7-list>

            <f7-block class="margin-vertical">
                <f7-button large fill
                           :class="{ 'disabled': !canParse || parsing }"
                           :text="parsing ? tt('Parsing...') : tt('Parse & Preview')"
                           @click="parseFile">
                </f7-button>
            </f7-block>

            <f7-block class="text-align-center text-color-gray" v-if="parsing">
                <f7-preloader></f7-preloader>
            </f7-block>
        </template>

        <template v-if="!loading && parsedItems">
            <f7-block-title>
                {{ tt('Parsed Transactions') }}: {{ parsedItems.length }}
                <span class="text-color-gray" v-if="parsedTotalCount > parsedItems.length">
                    ({{ tt('Total') }}: {{ parsedTotalCount }})
                </span>
            </f7-block-title>

            <f7-list strong inset dividers media-list class="margin-vertical"
                     v-if="parsedItems.length > 0">
                <f7-list-item v-for="(item, idx) in parsedItems"
                              :key="idx"
                              :title="getItemTitle(item)"
                              :after="getItemAmount(item)"
                              :footer="getItemFooter(item)"
                              :checkbox="true"
                              :checked="item.selected"
                              @change="item.selected = !item.selected">
                    <template #media>
                        <div class="import-transaction-check"
                             :class="{ 'text-income': item.type === TransactionType.Income, 'text-expense': item.type === TransactionType.Expense }"
                             v-if="!item.valid">
                            <f7-icon f7="exclamationmark_triangle" color="orange"></f7-icon>
                        </div>
                        <div class="import-transaction-check text-color-gray" v-else>
                            <small>{{ idx + 1 }}</small>
                        </div>
                    </template>
                </f7-list-item>
            </f7-list>

            <f7-list strong inset dividers class="margin-vertical" v-else>
                <f7-list-item :title="tt('No transactions found in file')"></f7-list-item>
            </f7-list>

            <f7-block class="margin-vertical" v-if="parsedItems.length > 0">
                <f7-button large fill
                           :class="{ 'disabled': !hasValidSelectedItems || importing }"
                           :text="importing ? tt('Importing...') : tt('Import Selected') + ` (${selectedCount})`"
                           @click="importSelected">
                </f7-button>
                <f7-button large
                           :class="{ 'margin-top': true, 'disabled': !hasValidItems || importing }"
                           :text="tt('Import All Valid') + ` (${validCount})`"
                           @click="importAll">
                </f7-button>
                <f7-link class="text-align-center margin-top display-block"
                         :class="{ 'disabled': importing }"
                         @click="resetSelection(true)"
                         :text="tt('Select All')">
                </f7-link>
                <f7-link class="text-align-center margin-top display-block"
                         :class="{ 'disabled': importing }"
                         @click="backToFileSelect"
                         :text="tt('Choose Another File')">
                </f7-link>
            </f7-block>
        </template>

        <input ref="fileInput" type="file" style="display: none"
               accept=".csv,.xlsx" @change="onFileSelected($event)" />
    </f7-page>
</template>

<script setup lang="ts">
import { ref, computed, useTemplateRef } from 'vue';
import type { Router } from 'framework7/types';

import { useI18n } from '@/locales/helpers.ts';
import { useI18nUIComponents, showLoading, hideLoading } from '@/lib/ui/mobile.ts';
import { isDataImportingEnabled } from '@/lib/server_settings.ts';
import { detectFileEncoding } from '@/lib/file.ts';
import { SUPPORTED_IMPORT_FILE_CATEGORY_AND_TYPES } from '@/consts/file.ts';

import { useTransactionsStore } from '@/stores/transaction.ts';

import { TransactionType } from '@/core/transaction.ts';

import { ImportTransaction, type ImportTransactionResponse } from '@/models/imported_transaction.ts';

import { getCurrentUnixTime } from '@/lib/datetime.ts';

interface FileTypeOption {
    type: string;
    name: string;
}

const props = defineProps<{
    f7router: Router.Router;
}>();

const { tt } = useI18n();
const { showToast, routeBackOnError } = useI18nUIComponents();

const transactionsStore = useTransactionsStore();

const fileInput = useTemplateRef<HTMLInputElement>('fileInput');

const loading = ref<boolean>(false);
const loadingError = ref<unknown | null>(null);
const selectedFileName = ref<string>('');
const selectedFile = ref<File | null>(null);
const detectedEncoding = ref<string>('');
const selectedFileType = ref<string>('');
const parsing = ref<boolean>(false);
const importing = ref<boolean>(false);

const parsedResponse = ref<ImportTransactionResponse[] | null>(null);
const parsedTotalCount = ref<number>(0);
const parsedItems = ref<ImportTransaction[] | null>(null);

const fileTypeOptions = computed<FileTypeOption[]>(() => {
    const options: FileTypeOption[] = [];

    for (const categoryAndTypes of SUPPORTED_IMPORT_FILE_CATEGORY_AND_TYPES) {
        for (const fileType of categoryAndTypes.fileTypes) {
            if (fileType.type === 'alipay_app_csv' || fileType.type === 'alipay_web_csv') {
                options.push({ type: fileType.type, name: fileType.name });
            } else if (fileType.type === 'wechat_pay_app' && fileType.subTypes) {
                for (const subType of fileType.subTypes) {
                    options.push({ type: subType.type, name: subType.name });
                }
            }
        }
    }

    return options;
});

const canParse = computed<boolean>(() => {
    return !!selectedFile.value && !!selectedFileType.value;
});

const hasValidItems = computed<boolean>(() => {
    return parsedItems.value ? parsedItems.value.some(item => item.valid) : false;
});

const hasValidSelectedItems = computed<boolean>(() => {
    return parsedItems.value ? parsedItems.value.some(item => item.selected && item.valid) : false;
});

const selectedCount = computed<number>(() => {
    return parsedItems.value ? parsedItems.value.filter(item => item.selected).length : 0;
});

const validCount = computed<number>(() => {
    return parsedItems.value ? parsedItems.value.filter(item => item.valid).length : 0;
});

function triggerFilePicker(): void {
    fileInput.value?.click();
}

function onFileSelected(event: Event): void {
    const target = event.target as HTMLInputElement;
    const file = target.files?.[0];

    if (!file) {
        return;
    }

    selectedFileName.value = file.name;
    selectedFile.value = file;
    parsedItems.value = null;
    parsedResponse.value = null;

    detectFileEncoding(file).then(encoding => {
        detectedEncoding.value = encoding;
    }).catch(() => {
        detectedEncoding.value = 'UTF-8';
    });
}

function resetSelection(selectAll: boolean): void {
    if (!parsedItems.value) {
        return;
    }

    for (const item of parsedItems.value) {
        item.selected = selectAll && item.valid;
    }
}

function parseFile(): void {
    if (!canParse.value || !selectedFile.value) {
        return;
    }

    parsing.value = true;
    showLoading(() => parsing.value);

    transactionsStore.parseImportTransaction({
        fileType: selectedFileType.value,
        fileEncoding: detectedEncoding.value || undefined,
        importFile: selectedFile.value
    }).then(response => {
        parsing.value = false;
        hideLoading();

        parsedResponse.value = response.items;
        parsedTotalCount.value = response.totalCount;

        parsedItems.value = response.items.map((item, index) => {
            const importTx = ImportTransaction.of(item, index);
            importTx.selected = importTx.valid;
            return importTx;
        });
    }).catch(error => {
        parsing.value = false;
        hideLoading();

        if (!error.processed) {
            showToast(error.message || error);
        }
    });
}

function importSelected(): void {
    if (!hasValidSelectedItems.value || !parsedItems.value) {
        return;
    }

    doImport(parsedItems.value.filter(item => item.selected && item.valid));
}

function importAll(): void {
    if (!hasValidItems.value || !parsedItems.value) {
        return;
    }

    resetSelection(true);
    doImport(parsedItems.value.filter(item => item.valid));
}

function doImport(transactions: ImportTransaction[]): void {
    const clientSessionId = `mobile-import-${getCurrentUnixTime()}`;

    importing.value = true;
    showLoading(() => importing.value);

    transactionsStore.importTransactions({
        transactions: transactions,
        clientSessionId: clientSessionId
    }).then(count => {
        importing.value = false;
        hideLoading();

        showToast(`${tt('Successfully imported')} ${count} ${tt('transactions')}`);

        // Reset to file selection after successful import
        selectedFileName.value = '';
        selectedFile.value = null;
        detectedEncoding.value = '';
        parsedItems.value = null;
        parsedResponse.value = null;
    }).catch(error => {
        importing.value = false;
        hideLoading();

        if (!error.processed) {
            showToast(error.message || error);
        }
    });
}

function backToFileSelect(): void {
    parsedItems.value = null;
    parsedResponse.value = null;
}

function getItemTitle(item: ImportTransaction): string {
    let title = item.originalCategoryName;

    if (!title || title === 'undefined') {
        if (item.type === TransactionType.Income) {
            title = tt('Income');
        } else if (item.type === TransactionType.Expense) {
            title = tt('Expense');
        } else if (item.type === TransactionType.Transfer) {
            title = tt('Transfer');
        } else if (item.type === TransactionType.ModifyBalance) {
            title = tt('Modify Balance');
        }
    }

    return title;
}

function getItemAmount(item: ImportTransaction): string {
    const amount = item.sourceAmount;
    const sign = item.type === TransactionType.Income ? '+' : item.type === TransactionType.Expense ? '-' : '';

    return `${sign}${amount} ${item.originalSourceAccountCurrency || ''}`;
}

function getItemFooter(item: ImportTransaction): string {
    const parts: string[] = [];

    if (item.comment) {
        parts.push(item.comment);
    }

    parts.push(item.originalSourceAccountName);

    if (!item.valid) {
        parts.push(`⚠ ${tt('Invalid')}`);
    }

    return parts.join(' · ');
}

function onPageAfterIn(): void {
    routeBackOnError(props.f7router, loadingError);

    if (!isDataImportingEnabled()) {
        showToast('Data importing is not enabled');
        props.f7router.back();
    }
}
</script>

<style scoped>
.import-transaction-check {
    width: 36px;
    height: 36px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 14px;
}
</style>
