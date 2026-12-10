<template>
  <div class="p-4 space-y-4">
    <h2 class="text-xl font-semibold">
      银行对账已挪到 ERP
    </h2>
    <p> 对账单上传、流水和凭证做账都在 ERP「财务管理」里做，客服平台不再提供对账页面。 </p>
    <div class="flex flex-wrap gap-3">
      <n-button
        type="primary"
        tag="a"
        :href="ERP_BANK_TRANSACTIONS_PAGE"
        target="_blank"
        rel="noopener"
      >
        打开 ERP「流水 & 凭证做账」
      </n-button>
      <n-button
        tag="a"
        :href="ERP_BANK_STATEMENTS_PAGE"
        target="_blank"
        rel="noopener"
      >
        打开 ERP「银行对账单」
      </n-button>
    </div>
  </div>
</template>

<script setup lang="ts">
  // 客服平台不加新功能（POS-1348）：原来的对账页面删除，只留跳到 ERP 的入口，免得两套对账页
  // ERP 线上地址同 src/store/aaden/erpBackupApi.js 里其他跳 ERP 的入口（hash 路由）
  const ERP_BANK_TRANSACTIONS_PAGE = 'https://erp.aaden.io/#/finance/bank-transactions'
  const ERP_BANK_STATEMENTS_PAGE = 'https://erp.aaden.io/#/finance/bank-statements'
</script>
