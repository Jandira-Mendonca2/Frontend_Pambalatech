<template>
  <v-app class="landingPage">
    <AppMenu />

    <v-main>
      <v-container fluid class="landing-container">
        <v-row>
          <v-col cols="12">

            <!-- Apresentação principal -->
            <v-row class="hero-section d-flex align-center justify-around">
              <v-col class="text-center hero-text" cols="12" sm="6">
                <h1 class="title1">Pambalatech</h1>

                <p class="par1">
                  Aqui encontras as melhores opções de
                  <br class="d-none d-sm-inline">
                  produtos electrônicos de
                  <br class="d-none d-sm-inline">
                  segunda mão.
                </p>

                <v-btn
                  class="text-none mt-6 mt-sm-8 btn1 rounded-pill"
                  size="large"
                  variant="flat"
                  @click="handleHeroBuy"
                >
                  Comprar
                  <v-icon
                    icon="mdi-arrow-right-circle"
                    class="ml-1"
                  />
                </v-btn>
              </v-col>

              <v-col
                cols="12"
                sm="5"
                md="4"
                class="hero-image-col"
              >
                <v-img
                  src="/img/laptop.jpg"
                  alt="Computador portátil"
                  cover
                  class="img"
                />
              </v-col>
            </v-row>

            <hr class="mt-2">

            <!-- Categorias e produtos -->
            <v-col class="px-0">

              <!-- Categorias -->
              <v-col cols="12" class="px-0">
                <v-card flat class="category mb-2">
                  <v-card-title class="subt text-center">
                    Categorias
                  </v-card-title>
                </v-card>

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
                      :key="category"
                      :value="category"
                      class="text-none rounded-pill mr-2 btn3"
                    >
                      {{ category }}
                    </v-tab>
                  </v-tabs>
                </v-card>
              </v-col>

              <!-- Produtos populares -->
              <Popular
                :categories="categories"
                :products="populars"
              />

              <!-- Avaliações -->
              <v-col cols="12" class="px-0">
                <v-card flat class="category mb-2">
                  <v-card-title class="subt text-center">
                    Avaliações
                  </v-card-title>

                  <v-btn class="rounded-pill btn2 ga-1">
                    Mais
                    <v-icon icon="mdi-arrow-right-circle" />
                  </v-btn>
                </v-card>

                <Avaliacoes />
              </v-col>

            </v-col>
          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>

  <Footer />
</template>

<script setup>
import { ref } from 'vue'

import AppMenu from '../../components/menu/AppMenu.vue'
import Footer from '../../components/footer.vue'
import Avaliacoes from '../../components/card/avaliacoes.vue'
import Popular from '../../components/card/Popular.vue'

// Autenticação e navegação
const route = useRoute()
const router = useRouter()

const { isAuthenticated } = useAuth()

// Categorias
const tab = ref('Telemóveis')

const categories = [
  'Telemóveis',
  'Computadores',
  'Smartwatches',
  'Jogos',
  'Smart Home'
]

// Produtos de demonstração
const populars = ref([
  {
    id: 1,
    name: 'Laptop',
    image: '/img/laptop.jpg',
    description: 'Descrição do computador portátil.',
    price: 250000,
    condition: 'Usado',
    category: 'Computadores'
  },
  {
    id: 2,
    name: 'Computador',
    image: '/img/laptop.jpg',
    description: 'Descrição do computador.',
    price: 300000,
    condition: 'Novo',
    category: 'Computadores'
  },
  {
    id: 3,
    name: 'Smartphone',
    image: '/img/laptop.jpg',
    description: 'Descrição do smartphone.',
    price: 150000,
    condition: 'Recondicionado',
    category: 'Telemóveis'
  },
  {
    id: 4,
    name: 'Smartphone',
    image: '/img/laptop.jpg',
    description: 'Descrição do smartphone.',
    price: 120000,
    condition: 'Usado',
    category: 'Telemóveis'
  },
  {
    id: 5,
    name: 'Smartphone',
    image: '/img/laptop.jpg',
    description: 'Descrição do smartphone.',
    price: 180000,
    condition: 'Novo',
    category: 'Telemóveis'
  },
  {
    id: 6,
    name: 'Smartphone',
    image: '/img/laptop.jpg',
    description: 'Descrição do smartphone.',
    price: 100000,
    condition: 'Usado',
    category: 'Telemóveis'
  },
  {
    id: 7,
    name: 'Smartphone',
    image: '/img/laptop.jpg',
    description: 'Descrição do smartphone.',
    price: 90000,
    condition: 'Recondicionado',
    category: 'Telemóveis'
  },
  {
    id: 8,
    name: 'Smartphone',
    image: '/img/laptop.jpg',
    description: 'Descrição do smartphone.',
    price: 110000,
    condition: 'Usado',
    category: 'Telemóveis'
  }
])

// Redireccionar para login ou catálogo
function handleHeroBuy() {
  if (!isAuthenticated.value) {
    router.push({
      path: '/Login',
      query: {
        redirect: route.fullPath
      }
    })

    return
  }

  router.push('/Catalogue')
}
</script>

<style scoped>
/* Estrutura principal */
.landing-container {
  padding-inline: 24px;
}

/* Apresentação */
.hero-section {
  min-height: 400px;
  padding: 16px 0 32px;
  gap: 24px;
}

.title1 {
  font-size: clamp(36px, 6vw, 50px);
  font-weight: 700;
  line-height: 1.1;
  color: #c07d33;
  margin-top: 40px;
}

.par1 {
  color: #000;
  margin-top: 16px;
  line-height: 1.6;
}

.btn1 {
  color: #c07d33;
  background-color: #f3f4f6;
  border: 1px solid #000;
  min-height: 48px;
  height: auto;
  padding-inline: 28px;
}

.img {
  width: 100%;
  height: 300px;
  border-radius: 16px;
  z-index: 1;
}

/* Categorias */
.subt {
  color: #c07d33;
  font-weight: 700;
  font-size: 24px;
  margin: 0;
  padding: 8px 16px;
  white-space: normal;
}

.category {
  text-align: center;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 12px;
}

.btn2 {
  min-height: 34px;
  height: auto;
  color: #c07d33;
}

.btn3 {
  background-color: #2c3e50 !important;
  color: #fff !important;
}

.category-tabs {
  max-width: 100%;
}

.category-tabs :deep(.v-slide-group__content) {
  gap: 4px;
}

/* Responsividade */
@media (max-width: 960px) {
  .hero-section {
    min-height: auto;
  }

  .title1 {
    margin-top: 20px;
  }
}

@media (max-width: 600px) {
  .landing-container {
    padding-inline: 12px;
  }

  .hero-section {
    padding: 8px 0 24px;
    gap: 8px;
  }

  .hero-image-col {
    padding-top: 0;
  }

  .img {
    height: 220px;
  }

  .subt {
    font-size: 21px;
  }

  .category {
    gap: 6px;
  }
}
</style>
