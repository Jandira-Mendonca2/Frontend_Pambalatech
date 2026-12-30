
<template>
  <v-col
    v-for="card in cardList"
    :key="card.id"
    cols="12"
    sm="12"
  >
    <!-- Cabeçalho da categoria -->
    <v-card flat class="category mb-2">
      <v-card-title class="subt text-center">
        {{ card.title }}
      </v-card-title>

      <v-btn class="rounded-pill btn2 ga-1">
        Mais
        <v-icon icon="mdi-arrow-right-circle" />
      </v-btn>
    </v-card>

    <!-- Lista de produtos -->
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
                <div class="d-flex align-center justify-center fill-height">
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
                :color="isFavorite(popular) ? 'red' : 'grey-darken-2'"
              >
                {{ isFavorite(popular) ? 'mdi-heart' : 'mdi-heart-outline' }}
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
              <v-icon start style="color: #c07d33;">
                mdi-cart-plus
              </v-icon>
              Comprar
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-col>
    </v-row>
  </v-col>

  <!-- Notificação -->
  <v-snackbar
    v-model="snackbar"
    color="#2c3e50"
    timeout="2500"
    location="bottom"
  >
    {{ notificationMessage }}
  </v-snackbar>
</template>

<script setup>
import { ref, computed } from 'vue'

import { cardList } from '../../utils/cardTitle.ts'
import { getHomeProducts } from '~/utils/products'

const route = useRoute()
const router = useRouter()

const { role, user, isAuthenticated } = useAuth()

const tab = ref('telemoveis')
const snackbar = ref(false)
const notificationMessage = ref('')

// Lista de produtos
const populars = computed(() =>
  getHomeProducts(role.value, user.value?.id)
)

// Lista de favoritos
const favoriteProducts = ref([])

function isFavorite(product) {
  return favoriteProducts.value.some(
    item => item.id === product.id
  )
}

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

// Formatação do preço
function formatPrice(price) {
  const value = Number(price)

  if (!Number.isFinite(value)) return price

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

// Comprar produto
function handleBuy(product) {
  if (!isAuthenticated.value) {
    router.push({
      path: '/Login',
      query: { redirect: route.fullPath }
    })

    return
  }

  notificationMessage.value = `${product.name} seleccionado.`
  snackbar.value = true

  // A integração com o carrinho será implementada posteriormente.
}
</script>

<style scoped>
.popular-col {
  display: flex;
}

/* Cartão */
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

/* Imagem */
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

/* Botão */
.product-actions {
  display: flex;
  gap: 8px;
  padding: 12px 16px 16px;
}

.cart-button {
  /* flex: 1; */
  width: 200px;
  font-size: 12px;
  text-transform: none;
  background-color: #059669;
  border: 1px solid black;
}

/* Cabeçalho das categorias */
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

/* Responsividade */
@media (max-width: 600px) {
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
