##  Sinkronisasi Fork dengan Repositori Utama
### Welcome to the WebDevCollaborationProject wiki!
Untuk memastikan fork Anda memiliki semua perubahan terbaru dari repositori utama, Anda perlu menyinkronkan fork dengan repositori utama. Sinkronisasi ini penting agar fork Anda tidak ketinggalan perubahan yang dilakukan di repositori utama.
1. Tambahkan Remote Upstream
Tambahkan remote upstream ke repositori lokal fork Anda. Remote upstream adalah referensi ke repositori utama dari mana Anda melakukan fork. 

2. Fetch Perubahan dari Upstream
Fetch akan mengambil semua perubahan terbaru dari remote upstream tanpa mengubah branch lokal Anda.

3. Beralih ke Branch Utama Lokal
Pindah ke branch utama lokal Anda di mana Anda ingin menggabungkan perubahan.

4. Gabungkan Perubahan dari Upstream
Gabungkan perubahan dari upstream ke branch lokal Anda. Jika ada konflik, Anda perlu menyelesaikannya secara manual.

5. Push Perubahan ke Fork
Setelah berhasil melakukan merge, push perubahan ke repositori fork Anda untuk memastikan bahwa fork Anda terbaru.

### Berikut adalah contoh kode lengkapnya
1. Tambahkan remote upstream
`git remote add upstream https://github.com/analativach/WebDevCollaborationProject.git`

2. Fetch perubahan dari remote upstream
`git fetch upstream`

3. Beralih ke branch utama lokal
`git checkout main`

4. Gabungkan perubahan dari upstream/main ke branch lokal main
`git merge upstream/main`

5. Push perubahan ke repositori fork Anda
`git push origin main`

