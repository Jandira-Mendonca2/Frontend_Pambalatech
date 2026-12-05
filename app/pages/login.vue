<template>
  <v-container>
    <v-row align="center" justify="center">
      <v-col cols="12" sm="10">
        <v-card class="elevation-6 mt-10">
          <v-window v-model="step">
            <v-window-item :value="1 ">
              <v-row>
                <v-col cols="12" sm="6">
                  <v-card-text class="mt-12">
                    <h4 class="text-center">Entre em sua conta</h4>
                    <h6 class="text-center">Ao entrar em sua conta poderá realizar compras <br> e participar dos eventos.</h6>
                    <v-row align="center" justify="center">
                      <v-col cols="12" sm="8">
                        <v-text-field label="Email" outlined dense color="#2c3e50" autocomplete="false" class="mt-16"></v-text-field>
                        <v-text-field label="Password" outlined dense color="blue" autocomplete="false" type="password"></v-text-field>
                        <v-row>
                          <v-col cols="12" sm="7">
                            <v-checkbox label="Lembre-me" class="mt-n1" color="#2c3e50"></v-checkbox>
                          </v-col>
                          <v-col cols="12" sm="5">
                            <span class="caption blue--text">Esqueceu a password?</span>
                          </v-col>
                        </v-row>
                        <v-btn color="#2c3e50" dark block tile class="rounded-pill">
                          Entrar
                        </v-btn>
                        <h5 class="text-center black--text mt-4 mb-3 ">Não possui uma conta?</h5>
                        <h5 class="text-center black--text font-bold mt-4 mb-3 ">Registar agora</h5>
                        <div class="d-flex justify-space-between align-center mx-10 mb-16">
                          <v-btn depressed outlined color="grey">
                            <v-icon color="red">
                              mdi-google</v-icon>
                          </v-btn>
                          <v-btn depressed outlined color="grey">
                            <v-icon color="#FFC107,#F44336, #9C27B0">mdi-instagram</v-icon>
                          </v-btn>
                          <v-btn outlined depressed color="grey">
                            <v-icon color="blue">mdi-facebook</v-icon>
                          </v-btn>
                        </div>
                        <h6  class="text-sm text-center font-bold" >Termos de uso e serviço</h6>

                      </v-col>
                    </v-row>
                  </v-card-text>
                </v-col>
                <v-col cols="12" sm="6" class="bg-[#2c3e50] rounded-bs-circle">
                  <div style="padding: 180px 0; align-items: center; display: flex; justify-content: center;">
                    <v-card class="bg-[#f3f4f6]" style="height: 250px; width: 250px;">
                      <v-img src="../../public/img/logo_pambalatech_fundo_preto.png"></v-img>
                    </v-card>
                  </div>
                  <h6  class="text-sm text-center" style="color: #c07d33;">@2026 Pambalatech</h6>
                </v-col>
              </v-row>
            </v-window-item>
          </v-window>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
  
  export default{
    data:()=>({
      stop: 1
    }),
    props:{
      source:String
    }
  }
</script>

<style>
.v-application .rounded-bl-xl{
  border-bottom-left-radius: 300px !important;
  /* border-top-right-radius: 300pw !important; */
}
.v-application .rounded-br-xl{
  border-bottom-right-radius: 300px !important;

}
</style>