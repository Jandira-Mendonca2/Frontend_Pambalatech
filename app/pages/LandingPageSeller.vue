<template>
  <v-app class="landingPageVendedor">
    <AppMenu />

    <v-main>
      <v-container fluid>
        <v-row>
          <v-col cols="12">
            <!-- Secção principal -->
            <v-row class="hero-row d-flex align-center justify-around">
              <v-col class="text-center hero-text" cols="12" sm="6">
                <h1 class="title1">Pambalatech</h1>

                <p class="par1">
                  Aqui encontras as melhores opções de
                  <br class="d-none d-sm-inline">
                  produtos electrônicos de
                  <br class="d-none d-sm-inline">
                  segunda mão.
                </p>

                <div class="d-flex flex-column flex-sm-row justify-center align-center ga-3 mt-6 mt-sm-8">
                  <v-btn
                    class="text-none btn1 rounded-pill"
                    size="x-large"
                    variant="flat"
                    @click="handleHeroBuy"
                  >
                    Comprar
                    <v-icon icon="mdi-arrow-right-circle" />
                  </v-btn>

                  <v-btn
                    class="text-none btn1 rounded-pill"
                    size="x-large"
                    variant="flat"
                    to="/dashboards/vendedor/Product?novo=1"
                  >
                    Novo produto
                    <v-icon icon="mdi-plus-circle" class="ml-1" />
                  </v-btn>
                </div>
              </v-col>

              <v-col cols="12" sm="4" class="px-4 px-sm-2">
                <v-img
                  src="/img/laptop.jpg"
                  alt="Computador portátil"
                  cover
                  class="img"
                  height="300"
                  width="100%"
                />
              </v-col>
            </v-row>

            <hr class="mt-4 mt-sm-2">

            <!-- Categorias e produtos -->
            <div class="categories-section">
              <div class="d-flex flex-wrap align-center justify-center ga-3 mb-2">
                <h2 class="subt">Categorias</h2>
              </div>

              <v-card flat class="d-flex align-center justify-center">
                <v-tabs
                  v-model="tab"
                  color="#c07d33"
                  align-tabs="center"
                  class="mt-4 category-tabs"
                  show-arrows
                >
                  <v-tab
                    v-for="category in categories"
                    :key="category.value"
                    :value="category.value"
                    class="text-none rounded-pill mr-2 btn3"
                  >
                    {{ category.label }}
                  </v-tab>
                </v-tabs>
              </v-card>

              <Popular
                :products="populars"
                :selected-category="tab"
              />

              <!-- Avaliações -->
              <div class="d-flex flex-wrap align-center justify-center ga-3 mt-6 mb-2">
                <h2 class="subt">Avaliações</h2>

                <v-btn class="rounded-pill btn2 ga-1" size="small">
                  Mais
                  <v-icon icon="mdi-arrow-right-circle" />
                </v-btn>
              </div>

              <Avaliacoes />
            </div>
          </v-col>
        </v-row>
      </v-container>
    </v-main>

    <Footer />
  </v-app>
</template>

<script setup>
import { ref } from 'vue'

import AppMenu from '../../components/menu/AppMenu.vue'
import Footer from '../../components/footer.vue'
import Avaliacoes from '../../components/card/avaliacoes.vue'
import Popular from '../../components/card/Popular.vue'

const route = useRoute()
const router = useRouter()
const { isAuthenticated } = useAuth()

// Categorias disponíveis
const categories = [
  { label: 'Telemóveis', value: 'telemoveis' },
  { label: 'Computadores', value: 'computadores' },
  { label: 'Smartwatches', value: 'smartwatches' },
  { label: 'Jogos', value: 'jogos' },
  { label: 'Smart Home', value: 'smart-home' }
]

const tab = ref('telemoveis')

// Produtos de exemplo
const populars = ref([
  {
    id: 1,
    name: 'Laptop HP EliteBook',
    image: '/img/laptop.jpg',
    description: 'Computador portátil HP',
    price: 250000,
    category: 'computadores',
    condition: 'Usado'
  },
  {
    id: 2,
    name: 'Computador portátil',
    image: '/img/laptop.jpg',
    description: 'Computador para trabalho',
    price: 180000,
    category: 'computadores',
    condition: 'Usado'
  },
  {
    id: 3,
    name: 'Smartphone Samsung',
    image: '/img/laptop.jpg',
    description: 'Smartphone Samsung',
    price: 150000,
    category: 'telemoveis',
    condition: 'Novo'
  },
  {
    id: 4,
    name: 'iPhone',
    image: '/img/laptop.jpg',
    description: 'Smartphone Apple',
    price: 300000,
    category: 'telemoveis',
    condition: 'Usado'
  },
  {
    id: 5,
    name: 'Smartwatch',
    image: '/img/laptop.jpg',
    description: 'Relógio inteligente',
    price: 85000,
    category: 'smartwatches',
    condition: 'Novo'
  },
  {
    id: 6,
    name: 'Consola de jogos',
    image: '/img/laptop.jpg',
    description: 'Consola para jogos',
    price: 200000,
    category: 'jogos',
    condition: 'Usado'
  },
  {
    id: 7,
    name: 'Smart Home',
    image: '/img/laptop.jpg',
    description: 'Dispositivo inteligente',
    price: 95000,
    category: 'smart-home',
    condition: 'Novo'
  },
  {
    id: 8,
    name: 'Smartphone Xiaomi',
    image: '/img/laptop.jpg',
    description: 'Smartphone Xiaomi',
    price: 120000,
    category: 'telemoveis',
    condition: 'Usado'
  }
])

// Redireccionar para a página de catálogo
function handleHeroBuy() {
  if (!isAuthenticated.value) {
    router.push({
      path: '/Login',
      query: { redirect: route.fullPath }
    })
    return
  }

  router.push('/Catalogue')
}
</script>

<style scoped>
.hero-row {
  min-height: 360px;
  padding: 24px 0;
}

.title1 {
  font-size: clamp(34px, 8vw, 50px);
  font-weight: 700;
  line-height: 1.1;
  color: #c07d33;
  margin-top: 16px;
}

.par1 {
  color: #000;
  font-size: clamp(14px, 3.5vw, 16px);
  padding: 0 8px;
}

.btn1 {
  color: #c07d33;
  background-color: #f3f4f6;
  border: 1px solid black;
  min-height: 44px;
}

.img {
  width: 100%;
  height: 300px;
  z-index: 1;
  border-radius: 12px;
}

.subt {
  color: #c07d33;
  font-weight: bold;
  font-size: clamp(20px, 5vw, 24px);
  margin: 0;
}

.btn2 {
  min-height: 32px;
  color: #c07d33;
}

.btn3 {
  background-color: #2c3e50;
  color: #fff;
}

.categories-section {
  padding: 8px 0 32px;
}

.category-tabs :deep(.v-slide-group__content) {
  gap: 4px;
}

@media (max-width: 600px) {
  .hero-row {
    min-height: auto;
    padding: 16px 0 8px;
  }
}

.show-btns {
  color: #f3f4f6 !important;
}
</style>
