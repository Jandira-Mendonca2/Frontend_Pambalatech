
<template>
  <v-app class="index">
    <AppMenu />

    <v-main>
      <v-container fluid class="index-container">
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
                  <v-icon icon="mdi-arrow-right-circle" class="ml-1" />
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

            <!-- Categorias -->
            <v-col class="px-0">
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

              <!-- Listagem de produtos por categoria -->
              <v-col
                v-for="card in cardList"
                :key="card.id"
                cols="12"
                class="px-0"
              >
                <!-- Cabeçalho -->
                <v-card flat class="category mb-2">
                  <v-card-title class="subt text-center">
                    {{ card.title }}
                  </v-card-title>

                  <v-btn class="rounded-pill btn2 ga-1">
                    Mais
                    <v-icon icon="mdi-arrow-right-circle" />
                  </v-btn>
                </v-card>

                <!-- Produtos -->
                <v-row justify="center">
                  <v-col
                    v-for="popular in populars.slice(0, card.limit)"
                    :key="popular.id"
                    cols="12"
                    sm="6"
                    md="4"
                    lg="3"
                    class="popular-col"
                  >
                    <v-card
                      class="product-card"
                      rounded="lg"
                      elevation="0"
                      border
                    >
                      <!-- Imagem -->
                      <div class="image-container">
                        <v-img
                          :src="popular.image"
                          :alt="popular.name"
                          height="210"
                          cover
                          class="product-image"
                        >
                          <template #placeholder>
                            <div
                              class="d-flex align-center justify-center fill-height"
                            >
                              <v-progress-circular
                                indeterminate
                                color="#c07d33"
                              />
                            </div>
                          </template>

                          <template #error>
                            <div class="image-error">
                              <v-icon size="45" color="grey">
                                mdi-image-off
                              </v-icon>
                              <span>Imagem indisponível</span>
                            </div>
                          </template>
                        </v-img>

                        <!-- Condição -->
                        <v-chip
                          class="condition-chip"
                          size="small"
                          :color="getConditionColor(popular.condition)"
                          variant="flat"
                        >
                          {{ popular.condition || 'Usado' }}
                        </v-chip>

                        <!-- Favorito -->
                        <v-btn
                          icon
                          size="small"
                          variant="flat"
                          color="white"
                          class="favorite-button"
                          @click="toggleFavorite(popular)"
                        >
                          <v-icon
                            :color="
                              isFavorite(popular)
                                ? 'red'
                                : 'grey-darken-2'
                            "
                          >
                            {{
                              isFavorite(popular)
                                ? 'mdi-heart'
                                : 'mdi-heart-outline'
                            }}
                          </v-icon>
                        </v-btn>
                      </div>

                      <!-- Informações -->
                      <v-card-text class="product-info">
                        <div class="text-caption category-name">
                          {{ popular.category || card.title }}
                        </div>

                        <h3 class="product-name">
                          {{ popular.name }}
                        </h3>

                        <p class="product-description">
                          {{ popular.description }}
                        </p>

                        <div class="product-price">
                          {{ formatPrice(popular.price) }}
                        </div>
                      </v-card-text>

                      <!-- Acções -->
                      <v-card-actions class="product-actions">
                        <v-btn
                          rounded="pill"
                          class="cart-button"
                          @click="handleBuy(popular)"
                        >
                          <v-icon start>
                            mdi-cart-plus
                          </v-icon>
                          Comprar
                        </v-btn>
                      </v-card-actions>
                    </v-card>
                  </v-col>
                </v-row>
              </v-col>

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

    <!-- Notificação -->
    <v-snackbar
      v-model="snackbar"
      color="#2c3e50"
      timeout="2500"
      location="bottom"
    >
      {{ notificationMessage }}
    </v-snackbar>
  </v-app>

  <Footer />
</template>

<script setup>
import { ref } from 'vue'

import AppMenu from '../../components/menu/AppMenu.vue'
import Footer from '../../components/footer.vue'
import { cardList } from '../../utils/cardTitle.ts'
import Avaliacoes from '../../components/card/avaliacoes.vue'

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

// Notificações
const snackbar = ref(false)
const notificationMessage = ref('')

// Favoritos
const favoriteProducts = ref([])

// Produtos
const populars = ref([
  {
    id: 1,
    name: 'Laptop',
    image: '/img/laptop.jpg',
    description: 'Descrição do computador portátil.',
    price: 'Preço',
    condition: 'Usado',
    category: 'Computadores'
  },
  {
    id: 2,
    name: 'Computador',
    image: '/img/laptop.jpg',
    description: 'Descrição do computador.',
    price: 250000,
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

// Redireccionar para o login
function redirectToLogin() {
  router.push({
    path: '/Login',
    query: {
      redirect: route.fullPath
    }
  })
}

// Comprar produto
function handleBuy(product) {
  if (!isAuthenticated.value) {
    redirectToLogin()
    return
  }

  notificationMessage.value = `${product.name} seleccionado.`
  snackbar.value = true

  // A integração com o carrinho será implementada posteriormente.
}

// Comprar através do banner principal
function handleHeroBuy() {
  if (!isAuthenticated.value) {
    redirectToLogin()
    return
  }

  router.push('/Catalogue')
}

// Formatar preço
function formatPrice(price) {
  const value = Number(price)

  if (!Number.isFinite(value)) {
    return price
  }

  return `${value.toLocaleString('pt-PT')} Kz`
}

// Cor da condição do produto
function getConditionColor(condition) {
  const colors = {
    Novo: 'success',
    Usado: 'warning',
    Recondicionado: 'info'
  }

  return colors[condition] || 'grey'
}

// Verificar favorito
function isFavorite(product) {
  return favoriteProducts.value.some(
    item => item.id === product.id
  )
}

// Adicionar ou remover favorito
function toggleFavorite(product) {
  if (isFavorite(product)) {
    favoriteProducts.value = favoriteProducts.value.filter(
      item => item.id !== product.id
    )

    notificationMessage.value = 'Produto removido dos favoritos.'
  } else {
    favoriteProducts.value.push(product)

    notificationMessage.value = 'Produto adicionado aos favoritos.'
  }

  snackbar.value = true
}
</script>

<style scoped>
/* Estrutura principal */
.index-container {
  padding-inline: 24px;
}

/* Apresentação principal */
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

/* Cartões de produtos */
.popular-col {
  display: flex;
}

.product-card {
  width: 100%;
  display: flex;
  flex-direction: column;
  background: white;
  border-color: #e5e7eb !important;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  overflow: hidden;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(44, 62, 80, 0.12) !important;
}

/* Imagem do produto */
.image-container {
  position: relative;
  overflow: hidden;
}

.product-image {
  transition: transform 0.4s ease;
}

.product-card:hover .product-image {
  transform: scale(1.05);
}

.image-error {
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 8px;
  color: grey;
}

/* Condição */
.condition-chip {
  position: absolute;
  top: 12px;
  left: 12px;
  font-weight: 600;
}

/* Favoritos */
.favorite-button {
  position: absolute;
  top: 10px;
  right: 10px;
}

/* Informações */
.product-info {
  flex-grow: 1;
  padding: 16px;
}

.category-name {
  color: #c07d33;
  font-weight: 600;
  margin-bottom: 5px;
}

.product-name {
  color: #2c3e50;
  font-size: 17px;
  font-weight: 600;
  min-height: 48px;
}

.product-description {
  color: #666;
  font-size: 13px;
  margin-top: 8px;
}

.product-price {
  color: #c07d33;
  font-size: 20px;
  font-weight: 700;
  margin-top: 12px;
}

/* Acções */
.product-actions {
  display: flex;
  gap: 8px;
  padding: 12px 16px 16px;
}

.cart-button {
  flex: 1;
  font-size: 14px;
  font-weight: bold;
  text-transform: none;
  background-color: #059669;
  border: 1px solid black;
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
  .index-container {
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

  .product-name {
    min-height: auto;
  }

  .product-price {
    font-size: 18px;
  }
}

@media (max-width: 400px) {
  .product-actions {
    flex-direction: column;
  }

  .cart-button {
    width: 100%;
  }
}
</style>
