<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary" class="custom-header">
        <div class="header-content">
          <ion-title class="ion-text-center main-title">CryptoPrice</ion-title>
          <div class="ion-text-center subtitle">Harga & Peringkat Cryptocurrency Real-Time</div>
          <div class="datetime-inline">
            <span>{{ formattedDateTime }}</span>
          </div>
        </div>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      
      <div class="header-controls">
        <ion-button expand="block" @click="fetchCryptoData" :disabled="isLoading">
          <ion-icon :icon="refresh" slot="start"></ion-icon>
          {{ isLoading ? 'Memuat...' : 'Refresh' }}
        </ion-button>
        
        <div class="sync-status-only">
          <small>{{ syncStatus }}</small>
        </div>
      </div>

      <div v-if="isLoading && cryptos.length === 0" class="ion-text-center ion-padding">
        <ion-spinner name="crescent"></ion-spinner>
        <p>Memuat data cryptocurrency...</p>
      </div>

      <ion-card v-else-if="errorMessage" color="danger">
        <ion-card-header>
          <ion-card-title>Gagal Memuat Data</ion-card-title>
        </ion-card-header>
        <ion-card-content>
          {{ errorMessage }}
        </ion-card-content>
      </ion-card>

      <ion-list v-else>
        <ion-item v-for="crypto in cryptos" :key="crypto.id">
          <ion-badge slot="start" color="primary" class="rank-badge">
            {{ crypto.rank }}
          </ion-badge>
          
          <ion-label>
            <h2>{{ crypto.name }}</h2>
            <p>{{ crypto.symbol }}</p>
          </ion-label>
          
          <div slot="end" class="price-tag">
            <small>USD</small>
            <h3>{{ formatPrice(crypto.price_usd) }}</h3>
          </div>
        </ion-item>
      </ion-list>

    </ion-content>

    <!-- FOOTER FIXED DI BAWAH -->
    <ion-footer>
      <ion-toolbar>
        <div class="footer-content">
          <p>Data diperbarui secara langsung dari CoinLore API</p>
          <a href="https://api.coinlore.net/api/tickers/" target="_blank">api.coinlore.net/api/tickers/</a>
        </div>
      </ion-toolbar>
    </ion-footer>

  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted, computed } from 'vue';
import {
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent,
  IonButton, IonIcon, IonSpinner, IonCard, IonCardHeader,
  IonCardTitle, IonCardContent, IonList, IonItem, IonLabel,
  IonBadge, IonFooter
} from '@ionic/vue';
import { refresh } from 'ionicons/icons';

interface CryptoData {
  id: string;
  rank: string;
  name: string;
  symbol: string;
  price_usd: string;
}

interface ApiResponse {
  data: CryptoData[];
  info: {
    coins_num: number;
    time: number;
  };
}

const cryptos = ref<CryptoData[]>([]);
const isLoading = ref<boolean>(false);
const errorMessage = ref<string>('');
const timeOffset = ref<number>(0);
const currentTime = ref<Date>(new Date());
const syncStatus = ref<string>('⏱️ Sinkronisasi: Menunggu...');

const formatPrice = (price: string): string => {
  const num = parseFloat(price);
  if (num >= 1) return '$' + num.toFixed(2);
  if (num >= 0.01) return '$' + num.toFixed(4);
  return '$' + num.toFixed(6);
};

const formattedDateTime = computed(() => {
  const now = currentTime.value;
  const dateStr = now.toLocaleDateString('id-ID', { 
    weekday: 'long', year: 'numeric', month: 'long', day: 'numeric', timeZone: 'Asia/Jakarta' 
  });
  const timeStr = now.toLocaleTimeString('id-ID', { 
    hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: false, timeZone: 'Asia/Jakarta' 
  });
  return `${dateStr} | ${timeStr} WIB`;
});

const fetchCryptoData = async () => {
  isLoading.value = true;
  errorMessage.value = '';
  syncStatus.value = '⏱️ Sinkronisasi: Mengambil data...';
  const startTime = Date.now();

  try {
    const response = await fetch('https://api.coinlore.net/api/tickers/');
    if (!response.ok) throw new Error(`HTTP Error: ${response.status}`);
    
    const data: ApiResponse = await response.json();
    const endTime = Date.now();

    if (data.info && data.info.time) {
      const serverTimeMs = data.info.time * 1000;
      const roundTrip = endTime - startTime;
      const oneWay = roundTrip / 2;
      timeOffset.value = (serverTimeMs + oneWay) - endTime;
      syncStatus.value = '✅ Tersinkron dengan server';
    }

    cryptos.value = data.data;

  } catch (error: any) {
    errorMessage.value = error.message || 'Gagal memuat data';
    syncStatus.value = '❌ Gagal sinkronisasi';
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  fetchCryptoData();
  
  setInterval(() => {
    currentTime.value = new Date(Date.now() + timeOffset.value);
  }, 1000);
});
</script>

<style scoped>
.header-controls {
  margin-bottom: 15px;
}

.sync-status-only {
  text-align: center;
  margin-top: 8px;
}

.sync-status-only small {
  font-size: 0.7rem;
  color: #666;
}

/* Header custom untuk mengurangi jarak */
.custom-header {
  padding: 0;
}

.header-content {
  padding: 12px 16px 8px;
}

.main-title {
  font-size: 1.4rem !important;
  margin-bottom: 4px !important;
  padding: 0 !important;
}

.subtitle {
  font-size: 0.75rem;
  color: rgba(255,255,255,0.9);
  margin-bottom: 6px;
}

.datetime-inline {
  font-size: 0.7rem;
  color: rgba(255,255,255,0.85);
  text-align: center;
  padding-top: 4px;
  border-top: 1px solid rgba(255,255,255,0.2);
}

.rank-badge {
  font-size: 1rem;
  padding: 8px 12px;
  border-radius: 50%;
  margin-right: 10px;
}

.price-tag {
  text-align: right;
}

.price-tag small {
  color: #2e7d32;
  font-size: 0.7rem;
  display: block;
  font-weight: bold;
}

.price-tag h3 {
  color: #1565c0;
  margin: 0;
  font-size: 1.1rem;
}

/* Footer Fixed */
.footer-content {
  text-align: center;
  padding: 8px;
  font-size: 0.7rem;
  color: #666;
}

.footer-content p {
  margin: 0 0 4px 0;
}

.footer-content a {
  color: #3880ff;
  text-decoration: none;
  font-size: 0.65rem;
}
</style>