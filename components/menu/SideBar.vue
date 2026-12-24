<template>
  <nav>
    <v-app-bar color="#2c3e50" dark app class="line" height="70">
      <v-chip class="ma-2" color="grey darken-1" pill>
        {{role== 'admin' ? 'Administrador' : 'Vendedor'  }}
      </v-chip>
      <v-spacer></v-spacer>
      <v-text-field v-model="search" density="compact" rounded label="Pesquisar" variant="solo-filled" flat hide-details single-line prepend-inner-icon="mdi mdi-magnify" class=" mr-2" sm="2"/>
      <v-btn icon color="black" elevation="5" class="mr-2 rounded-circle" size="36">
        <v-icon color="white" size="20">mdi mdi-comment-text-multiple</v-icon>
      </v-btn>
      <v-btn icon color="black" elevation="5" class="mr-2 rounded-circle" size="36">
        <v-icon color="white" size="20">mdi mdi-bell</v-icon>
      </v-btn>
      <v-btn icon bg-color="#c07d33" elevation="5" class="mr-2 rounded-circle" size="large">
        <v-icon color="white" size="24">mdi mdi-account-check-outline</v-icon>
      </v-btn>
    </v-app-bar>
    <v-navigation-drawer v-model="drawer" dark app :rail="mini" :width="200" :rail-width="60" color="#2c3e50" permanent>
      <v-list v-model:selected="selectedItem" select-strategy="single-leaf" class=" d-flex flex-column ga-3">
        <v-list-item v-for="item in menuItems" :key="item.text"  :value="item.text" :title="mini ? undefined : item.text" :prepend-icon="item.icon" elevation="3" :to="item.to" :active="route.path === item.to" style="background-color: transparent; color: #c07d33;"  >
        </v-list-item>
      </v-list>
      <template #append>
        <v-list-item :prepend-icon="mini? 'mdi-chevron-right' : 'mdi-chevron-left'" :tile="mini ? undefined :'Recolher menu'" @click="mini = !mini"/>
      </template>
    </v-navigation-drawer>

  </nav>
</template>
<script>
  export default{
    props:{
      role:{
        type: String,
        default: 'seller',
        validator: value => ['admin', 'seller'].includes(value)
      }
    },

    data:()=>({
      drawer: null,
      mini: false,
      search: '',
      selectedItem: ['Dashhboard'],
      sellerItems: [
        {text: 'Dashboard', icon: "mdi-view-dashboard", to: "/dashboards/vendedor/VendedorDashboard"},
        {text: 'Produtos', icon: "mdi-package-variant", to:'/dashboards/vendedor/Product'},
        {text: 'Clientes', icon: "mdi-account-group", to:'/dashboards/vendedor/Customer'},
        {text: 'Pedidos', icon: "mdi-cart-outline", to:'/dashboards/vendedor/Order'},
        {text: 'Vendas', icon: "mdi-cash-multiple", to:'/dashboards/vendedor/Sells'},
        {text: 'Definiçôes', icon: "mdi-cog-outline", to:'/dashboards/vendedor/Settings'},
      ],
      adminItems:[
        {text: 'Dashboard', icon: 'mdi-view-dashboard'},
        {text: 'Admins', icon: 'mdi-account-cog-outline'},
        {text: 'Publicações', icon: 'mdi-post-outline'},
        {text: 'Produtos', icon: 'mdi-package-variant'},
        {text: 'Transações', icon: 'mdi-briefcase-arrow-left-right '},
        {text: 'Usuários', icon: 'mdi-account-group'},
        {text: 'Definições', icon: 'mdi-cog-outline'},

      ]
    }),
    computed:{
      menuItems(){
        return this.role === 'admin' ? this.adminItems : this.sellerItems
      },
      route(){
        return this.$route
      }
    }
  }
</script>