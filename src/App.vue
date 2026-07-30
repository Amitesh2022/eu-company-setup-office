<script setup lang="ts">
import { onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { RouterLink, RouterView } from 'vue-router'
import { useDeliveryStore } from './store'
const store = useDeliveryStore()
const { approvedShare, offers, urgent } = storeToRefs(store)
onMounted(store.load)
</script>

<template><div class="shell"><aside><div class="brand">StartEU<span>one company setup journey</span></div><nav><RouterLink to="/">Setup cases</RouterLink><RouterLink to="/insights">Founder guidance</RouterLink></nav><div class="health"><i /> Java company setup service connected</div></aside><main><header><div><span class="eyebrow">Start and manage a company across Europe</span><h1>EU Company Setup Office</h1></div><button @click="store.addOffer">Add setup case</button></header><section class="summary"><article><small>Setups approved</small><strong>{{ approvedShare }}%</strong><div class="bar"><span :style="{ width: `${approvedShare}%` }" /></div></article><article><small>Companies supported</small><strong>{{ offers.length }}</strong><p>Shared setup view</p></article><article><small>Urgent setup tasks</small><strong>{{ urgent }}</strong><p>Needs adviser review</p></article></section><RouterView /></main></div></template>
