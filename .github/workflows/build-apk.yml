name: Build Peyvan Android APK

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build-apk:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Setup Java 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Prepare Peyvan web files & Capacitor Android
        run: |
          set -e
          mkdir -p www

          LATEST_ZIP=$(ls -v *.zip 2>/dev/null | tail -n 1 || true)
          if [ -n "$LATEST_ZIP" ]; then
            echo "Extracting $LATEST_ZIP..."
            unzip -o "$LATEST_ZIP" -d extracted_zip
          fi

          INDEX_PATH=""
          if [ -d extracted_zip ]; then
            INDEX_PATH=$(find extracted_zip -maxdepth 3 -name "index.html" | head -n 1)
          fi
          if [ -z "$INDEX_PATH" ]; then
            INDEX_PATH=$(find . -maxdepth 4 -name "index.html" ! -path "./www/*" ! -path "./android/*" ! -path "./node_modules/*" | head -n 1)
          fi
          if [ -z "$INDEX_PATH" ]; then
            echo "ERROR: index.html not found!"
            ls -la
            exit 1
          fi

          SRC_DIR=$(dirname "$INDEX_PATH")
          echo "App files found in: $SRC_DIR"
          for f in index.html config.js manifest.json sw.js icon-192.png icon-512.png icon-maskable-512.png; do
            if [ -f "$SRC_DIR/$f" ]; then cp "$SRC_DIR/$f" www/; fi
          done

          # Preserve user's root config.js if configured with Firebase or API key
          if [ -f "./config.js" ] && [ "$SRC_DIR" != "." ]; then
            if grep -q '"projectId": "[a-zA-Z0-9]' ./config.js || grep -qE '"sharedApiKey": "(AIza|AQ\.)' ./config.js; then
              cp ./config.js www/config.js
            fi
          fi

          npm init -y
          npm install @capacitor/core@6.2.0 @capacitor/cli@6.2.0 @capacitor/android@6.2.0
          cat << 'EOF' > capacitor.config.json
          {
            "appId": "com.peyvan.app",
            "appName": "پەیڤان",
            "webDir": "www",
            "bundledWebRuntime": false,
            "android": {
              "allowMixedContent": true
            }
          }
          EOF
          npx cap add android

      - name: Apply Peyvan Icon, Permissions & Native Download/Print Bridge
        run: |
          python3 -m pip install --quiet --break-system-packages pillow || python3 -m pip install --quiet pillow || true
          python3 - << 'PYEOF'
          import os, shutil

          src_icon = "www/icon-512.png" if os.path.exists("www/icon-512.png") else "www/icon-192.png"
          res_dir = "android/app/src/main/res"
          if os.path.exists(src_icon):
              try:
                  from PIL import Image
                  im = Image.open(src_icon).convert("RGBA")
                  anydpi = os.path.join(res_dir, "mipmap-anydpi-v26")
                  if os.path.exists(anydpi):
                      shutil.rmtree(anydpi)
                  sizes = {
                      "mipmap-mdpi": 48,
                      "mipmap-hdpi": 72,
                      "mipmap-xhdpi": 96,
                      "mipmap-xxhdpi": 144,
                      "mipmap-xxxhdpi": 192
                  }
                  for folder, px in sizes.items():
                      fdir = os.path.join(res_dir, folder)
                      os.makedirs(fdir, exist_ok=True)
                      resized = im.resize((px, px), Image.Resampling.LANCZOS)
                      for fname in ("ic_launcher.png", "ic_launcher_round.png", "ic_launcher_foreground.png"):
                          resized.save(os.path.join(fdir, fname), "PNG")
                  print("Peyvan HD icons applied successfully.")
              except Exception as e:
                  print("Icon step warning:", e)

          manifest_path = "android/app/src/main/AndroidManifest.xml"
          if os.path.exists(manifest_path):
              with open(manifest_path, "r", encoding="utf-8") as f:
                  xml = f.read()
              perms = [
                  'android.permission.INTERNET',
                  'android.permission.CAMERA',
                  'android.permission.RECORD_AUDIO',
                  'android.permission.MODIFY_AUDIO_SETTINGS',
                  'android.permission.READ_MEDIA_IMAGES',
                  'android.permission.READ_EXTERNAL_STORAGE',
                  'android.permission.WRITE_EXTERNAL_STORAGE'
              ]
              inject = []
              for p in perms:
                  if p not in xml:
                      inject.append(f'    <uses-permission android:name="{p}" />')
              if inject:
                  xml = xml.replace("</manifest>", "\n".join(inject) + "\n</manifest>")
              if 'android:usesCleartextTraffic' not in xml:
                  xml = xml.replace("<application", '<application android:usesCleartextTraffic="true"', 1)
              with open(manifest_path, "w", encoding="utf-8") as f:
                  f.write(xml)
              print("AndroidManifest permissions updated successfully.")
          PYEOF

          mkdir -p android/app/src/main/java/com/peyvan/app
          cat << 'JAVAEOF' > android/app/src/main/java/com/peyvan/app/MainActivity.java
          package com.peyvan.app;

          import android.app.DownloadManager;
          import android.content.ContentResolver;
          import android.content.ContentValues;
          import android.content.Context;
          import android.net.Uri;
          import android.os.Build;
          import android.os.Bundle;
          import android.os.Environment;
          import android.print.PrintAttributes;
          import android.print.PrintManager;
          import android.provider.MediaStore;
          import android.util.Base64;
          import android.webkit.DownloadListener;
          import android.webkit.JavascriptInterface;
          import android.webkit.URLUtil;
          import android.webkit.WebView;
          import android.webkit.WebViewClient;
          import android.widget.Toast;

          import com.getcapacitor.BridgeActivity;

          import java.io.File;
          import java.io.FileOutputStream;
          import java.io.OutputStream;

          public class MainActivity extends BridgeActivity {

              private WebView activePrintWebView;

              @Override
              protected void onCreate(Bundle savedInstanceState) {
                  super.onCreate(savedInstanceState);
                  if (this.bridge != null && this.bridge.getWebView() != null) {
                      WebView wv = this.bridge.getWebView();
                      wv.addJavascriptInterface(new PeyvanBridge(), "PeyvanNative");
                      wv.setDownloadListener(new DownloadListener() {
                          @Override
                          public void onDownloadStart(String url, String userAgent, String contentDisposition, String mimetype, long contentLength) {
                              if (url != null && (url.startsWith("http://") || url.startsWith("https://"))) {
                                  String guessed = URLUtil.guessFileName(url, contentDisposition, mimetype);
                                  enqueueExternalDownload(url, guessed, mimetype);
                              }
                          }
                      });
                  }
              }

              private String cleanFileName(String name, String fallback) {
                  if (name == null || name.trim().isEmpty()) {
                      return fallback;
                  }
                  String cleaned = name.replaceAll("[^a-zA-Z0-9._\\-\\u0600-\\u06FF ]", "-").trim();
                  return cleaned.isEmpty() ? fallback : cleaned;
              }

              private void enqueueExternalDownload(String url, String filename, String mimetype) {
                  try {
                      String safeName = cleanFileName(filename, "peyvan-book.pdf");
                      DownloadManager.Request req = new DownloadManager.Request(Uri.parse(url));
                      req.setTitle(safeName);
                      req.setDescription("Peyvan Download");
                      req.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
                      if (mimetype != null && !mimetype.isEmpty()) {
                          req.setMimeType(mimetype);
                      }
                      req.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, "Peyvan/" + safeName);
                      DownloadManager dm = (DownloadManager) getSystemService(Context.DOWNLOAD_SERVICE);
                      if (dm != null) {
                          dm.enqueue(req);
                      }
                  } catch (Exception e) {
                      e.printStackTrace();
                  }
              }

              private class PeyvanBridge {

                  @JavascriptInterface
                  public String saveBase64File(String filename, String mimeType, String base64Data) {
                      try {
                          byte[] bytes = Base64.decode(base64Data, Base64.DEFAULT);
                          String safeName = cleanFileName(filename, "peyvan-file");
                          String safeMime = (mimeType == null || mimeType.trim().isEmpty()) ? "application/octet-stream" : mimeType;

                          if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
                              ContentValues values = new ContentValues();
                              values.put(MediaStore.Downloads.DISPLAY_NAME, safeName);
                              values.put(MediaStore.Downloads.MIME_TYPE, safeMime);
                              values.put(MediaStore.Downloads.RELATIVE_PATH, Environment.DIRECTORY_DOWNLOADS + "/Peyvan");
                              ContentResolver resolver = getContentResolver();
                              Uri uri = resolver.insert(MediaStore.Downloads.EXTERNAL_CONTENT_URI, values);
                              if (uri == null) {
                                  return "ERR:MediaStore insert failed";
                              }
                              try (OutputStream os = resolver.openOutputStream(uri)) {
                                  if (os == null) return "ERR:Cannot open output stream";
                                  os.write(bytes);
                                  os.flush();
                              }
                          } else {
                              File dir = new File(Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_DOWNLOADS), "Peyvan");
                              if (!dir.exists()) {
                                  dir.mkdirs();
                              }
                              File outFile = new File(dir, safeName);
                              try (FileOutputStream fos = new FileOutputStream(outFile)) {
                                  fos.write(bytes);
                                  fos.flush();
                              }
                          }
                          return "OK:" + safeName;
                      } catch (Exception e) {
                          return "ERR:" + e.getMessage();
                      }
                  }

                  @JavascriptInterface
                  public String downloadUrl(String url, String filename) {
                      try {
                          String safeName = cleanFileName(filename, "peyvan-book.pdf");
                          enqueueExternalDownload(url, safeName, "application/pdf");
                          return "OK:" + safeName;
                      } catch (Exception e) {
                          return "ERR:" + e.getMessage();
                      }
                  }

                  @JavascriptInterface
                  public void printHtml(final String title, final String htmlContent) {
                      runOnUiThread(new Runnable() {
                          @Override
                          public void run() {
                              try {
                                  WebView printWv = new WebView(MainActivity.this);
                                  printWv.getSettings().setJavaScriptEnabled(false);
                                  printWv.setWebViewClient(new WebViewClient() {
                                      @Override
                                      public void onPageFinished(WebView view, String url) {
                                          try {
                                              PrintManager pm = (PrintManager) getSystemService(Context.PRINT_SERVICE);
                                              if (pm != null) {
                                                  String jobName = (title != null && !title.trim().isEmpty()) ? title : "Peyvan";
                                                  pm.print(jobName, view.createPrintDocumentAdapter(jobName), new PrintAttributes.Builder().build());
                                              }
                                          } catch (Exception ex) {
                                              Toast.makeText(MainActivity.this, "Print error: " + ex.getMessage(), Toast.LENGTH_SHORT).show();
                                          }
                                          activePrintWebView = null;
                                      }
                                  });
                                  activePrintWebView = printWv;
                                  printWv.loadDataWithBaseURL("https://localhost/", htmlContent, "text/html", "UTF-8", null);
                              } catch (Exception e) {
                                  Toast.makeText(MainActivity.this, "Print error: " + e.getMessage(), Toast.LENGTH_SHORT).show();
                              }
                          }
                      });
                  }
              }
          }
          JAVAEOF

          npx cap sync android

      - name: Build Debug APK
        working-directory: android
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: Rename and Export APK
        run: |
          mkdir -p release-apk
          cp android/app/build/outputs/apk/debug/app-debug.apk release-apk/Peyvan-App.apk

      - name: Upload Peyvan Android APK
        uses: actions/upload-artifact@v4
        with:
          name: Peyvan-Android-APK
          path: release-apk/Peyvan-App.apk
          retention-days: 30
