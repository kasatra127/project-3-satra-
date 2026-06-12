<script setup>
import { ref, onMounted } from 'vue';
import MyNavbar from '../components/MyNavbar.vue';

const formattedGreeting = ref("");

onMounted(() => {
  const namaUser = localStorage.getItem("namaUser") || "Admin SITTA";
  

  let message =
    "Selamat Malam";
          
  // Membuat format sapaan persis seperti desain HTML yang menggunakan Tailwind
  formattedGreeting.value = `${message}, <span class="text-orange-500">${namaUser}</span>!<br>
            <span class="text-2xl font-normal text-gray-700">Selamat datang di Dashboard SITTA UT</span>`;
});
</script>

<template>
  <!-- Wrapper halaman menggantikan body -->
  <div class="min-h-screen relative overflow-x-hidden bg-[#f0f8ff] font-['Roboto',_sans-serif] m-0">
    
    <!-- Memanggil komponen Navbar Vue-mu -->
    <MyNavbar />

    <!-- Header Wave -->
    <div  class="h-64 w-full"
    style="
    background: linear-gradient(
      150deg,
      #f8fafc 50%,
      #eaf3ff 100%
      );
  "></div>

    <!-- Main Content Area -->
    <main class="mx-auto px-4 !-mt-16 md:!-mt-24 lg:!-mt-40 relative z-20 pb-12 max-w-6xl">
        
        <!-- Card Welcome -->
        <div class="bg-white rounded-3xl shadow-xl p-8 mb-8 border border-gray-100 backdrop-blur-sm bg-white/90">
            <!-- Teks Sapaan Menggunakan v-html -->
            <h1 class="text-3xl font-bold text-blue-900 leading-snug m-0 text-left" v-html="formattedGreeting"></h1>
            <p class="text-gray-500 mt-2">Ringkasan aktivitas dan informasi sistem SITTA-UT Anda hari ini.</p>
        </div>

        <!-- Quick Menu Cards -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            
            <!-- Menggunakan router-link menggantikan tag <a href="..."> standar -->
            <router-link to="/stock" class="block no-underline">
                <div class="bg-gradient-to-br from-blue-50 to-blue-100 rounded-3xl shadow-lg p-6 flex items-center justify-between card-hover transition-all border border-blue-100">
                    <div>
                        <p class="text-gray-500 text-sm font-medium mb-1">Akses Cepat</p>
                        <h3 class="text-xl font-bold text-blue-700 m-0">Informasi Bahan Ajar</h3>
                    </div>
                   <div class="w-16 h-16 rounded-2xl bg-blue-500 text-white flex items-center justify-center shadow-lg">
                        <i class="fa-solid fa-book fa-fw fa-lg"></i>
                    </div>
                </div>
            </router-link>

            <router-link to="/tracking" class="block no-underline">
                <div class="bg-gradient-to-br from-orange-50 to-orange-100 rounded-3xl shadow-lg p-6 flex items-center justify-between card-hover transition-all border border-blue-100">
                    <div>       
                        <p class="text-gray-500 text-sm font-medium mb-1">Akses Cepat</p>
                        <h3 class="text-xl font-bold text-orange-500 m-0">Tracking Pengiriman</h3>
                    </div>
                   <div class="w-16 h-16 rounded-2xl bg-orange-500 text-white flex items-center justify-center shadow-lg">
                        <i class="fa-solid fa-truck-fast fa-fw fa-lg"></i>
                    </div>
                </div>
            </router-link>

                <div class="bg-gradient-to-br from-green-50 to-green-50 rounded-3xl shadow-lg p-6 flex items-center justify-between card-hover transition-all border border-blue-100">
                <div>
                    <p class="text-gray-500 text-sm font-medium mb-1">Akses Cepat</p>
                    <h3 class="text-xl font-bold text-green-600 m-0">Laporan & Histori</h3>
                </div>
                <div class="w-16 h-16 rounded-2xl bg-green-600 text-white flex items-center justify-center shadow-lg">
                    <i class="fa-solid fa-clipboard-list fa-fw fa-lg"></i>
                </div>
            </div>
            
        </div>
    </main>
  </div>
</template>

<style scoped>
/* Hover efek untuk Card yang diambil dari file CSS sebelumnya */
.card-hover {
  transition: all .3s ease;
}

.card-hover:hover {
  transform: translateY(-8px) scale(1.02);
  box-shadow: 0 20px 40px rgba(30,58,138,.15);
}
</style>