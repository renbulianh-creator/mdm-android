# mdm-android# Membangun APK Android (arm64-v8a, edisi "full") Mister Download Manager di cloud GitHub.
# Source: persis commit yang sama dengan zip Anda, diambil dari repo aslinya.
# Pakai: tab Actions > "Build APK MDM" > Run workflow. Hasil: tab Releases (dan Artifacts).
# Langkah build meniru CI resmi proyek (.github/workflows/android.yml), hanya untuk arm64-v8a.
name: Build APK MDM

on:
  workflow_dispatch:
    inputs:
      ref:
        description: "Commit atau branch sumber (kosongkan = sama dengan zip Anda)"
        required: false
        default: ""

permissions:
  contents: write

env:
  UPSTREAM: https://github.com/anefzaoui/misterdownloadmanager.git
  ZIP_COMMIT: 38ad148c94a57b1f5b07b4ae99011d8bd1f504c8

jobs:
  apk:
    name: APK arm64-v8a (full)
    runs-on: ubuntu-latest
    timeout-minutes: 240
    steps:
      - name: Ambil source code
        env:
          INPUT_REF: ${{ inputs.ref }}
        run: |
          ref="${INPUT_REF:-$ZIP_COMMIT}"
          git init -q .
          git remote add upstream "$UPSTREAM"
          if ! git fetch -q --depth 1 upstream "$ref"; then
            echo "::warning::'$ref' tidak ada di repo asli, memakai branch main"
            git fetch -q --depth 1 upstream main
          fi
          git checkout -q FETCH_HEAD
          git log -1 --format='Source: %H (%cI) %s'

      # Layar hitam di Browser MDM (WebView) pada sebagian HP: halaman digambar lewat software,
      # bukan GPU. Satu baris disisipkan di BrowserTabs.kt sebelum build.
      - name: Terapkan perbaikan layar hitam browser
        run: |
          f=android/app/src/main/java/com/misterdownloadmanager/android/BrowserTabs.kt
          n=$(grep -c 'private fun setUp(w: WebView) {' "$f")
          [ "$n" = "1" ] || { echo "::error::tempat perbaikan tidak ditemukan"; exit 1; }
          sed -i '/private fun setUp(w: WebView) {/a\        w.setLayerType(android.view.View.LAYER_TYPE_SOFTWARE, null)' "$f"
          grep -n -A2 'private fun setUp(w: WebView) {' "$f"

      - name: Baca versi alat dari source
        id: v
        run: |
          ndk=$(sed -n 's/^ *ndkVersion = "\([0-9.]*\)".*/\1/p' android/app/build.gradle.kts | head -1)
          gradle=$(sed -n 's/^ *GRADLE_VERSION: *"\{0,1\}\([0-9][0-9.]*\)"\{0,1\}.*/\1/p' .github/workflows/android.yml | head -1)
          cargo_ndk=$(sed -n 's/.*cargo install cargo-ndk --version \([0-9.]*\).*/\1/p' .github/workflows/android.yml | head -1)
          {
            echo "ndk=${ndk:-28.2.13676358}"
            echo "gradle=${gradle:-8.14.3}"
            echo "cargo_ndk=${cargo_ndk:-4.1.2}"
          } >> "$GITHUB_OUTPUT"
          cat "$GITHUB_OUTPUT"

      - uses: actions/setup-java@d1374f8ac74474200d16ef8ecee22c7ae7a51880 # v6.3.0
        with:
          distribution: temurin
          java-version: "21"

      - uses: gradle/actions/setup-gradle@8da46b539cd8fe6ab27ca75128919a18d757604c # v6.4.1
        with:
          gradle-version: ${{ steps.v.outputs.gradle }}

      - name: Rust untuk Android
        env:
          CARGO_NDK_VERSION: ${{ steps.v.outputs.cargo_ndk }}
        run: |
          rustup show active-toolchain || rustup toolchain install
          rustup target add aarch64-linux-android
          cargo install cargo-ndk --version "$CARGO_NDK_VERSION" --locked

      - name: NDK
        env:
          NDK_VERSION: ${{ steps.v.outputs.ndk }}
        run: |
          yes | "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" --install "ndk;$NDK_VERSION" > /dev/null
          echo "ANDROID_NDK_HOME=$ANDROID_HOME/ndk/$NDK_VERSION" >> "$GITHUB_ENV"

      # CMake dan libclang untuk BoringSSL yang dibangun dari source.
      - name: Paket Linux
        run: |
          sudo apt-get update
          sudo apt-get install -y cmake libclang-dev

      # ffmpeg milik MDM sendiri untuk arm64-v8a. Pertama kali dibangun (sekitar 20 menit),
      # run berikutnya diambil dari cache.
      - uses: ./.github/actions/ffmpeg-android
        with:
          abis: arm64-v8a

      - uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
        with:
          path: |
            ~/.cargo/registry
            ~/.cargo/git
          key: android-cargo-${{ hashFiles('Cargo.lock') }}
          restore-keys: android-cargo-

      - name: Build APK
        run: gradle -p android assembleFullDebug -Pmdm.abis=arm64-v8a -Pmdm.cargoProfile=android-ci --no-daemon

      - name: Periksa isi APK
        run: |
          apk=android/app/build/outputs/apk/full/debug/app-full-debug.apk
          ls -l "$apk"
          unzip -l "$apk" | grep 'lib/arm64-v8a/' | awk '{print $4}'
          unzip -l "$apk" | grep -q 'lib/arm64-v8a/libmdm.so' || { echo "::error::APK tidak berisi libmdm.so (arm64-v8a)"; exit 1; }
          for lib in libffmpeg.so libffprobe.so libpython.so libqjs.so lib7zz.so; do
            unzip -l "$apk" | grep -q "lib/arm64-v8a/$lib" || echo "::warning::APK tidak berisi $lib"
          done

      - name: Siapkan file APK
        run: |
          short=$(git rev-parse --short=8 HEAD)
          ver=$(sed -n 's/^version = "\(.*\)"/\1/p' Cargo.toml | head -1)
          mkdir -p "$RUNNER_TEMP/out"
          cp android/app/build/outputs/apk/full/debug/app-full-debug.apk \
            "$RUNNER_TEMP/out/MisterDownloadManager-${ver:-android}-full-arm64-v8a-$short.apk"
          ls -l "$RUNNER_TEMP/out"

      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: MDM-android-arm64-apk
          path: ${{ runner.temp }}/out/*.apk
          if-no-files-found: error

      # Rilis di repo Anda sendiri, supaya APK bisa diunduh langsung dari browser HP.
      - name: Terbitkan rilis
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          tag="apk-${{ github.run_number }}"
          commit=$(git rev-parse HEAD)
          gh release create "$tag" "$RUNNER_TEMP"/out/*.apk \
            --repo "$GITHUB_REPOSITORY" \
            --title "Mister Download Manager untuk Android (build ${{ github.run_number }})" \
            --notes "APK arm64-v8a, edisi full, dibangun dari commit $commit repo anefzaoui/misterdownloadmanager. Ditandatangani kunci debug: untuk memasang build yang lebih baru, hapus versi lama dulu."
          echo "APK: https://github.com/$GITHUB_REPOSITORY/releases/tag/$tag" >> "$GITHUB_STEP_SUMMARY"
