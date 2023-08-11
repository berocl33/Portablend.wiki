 Portablend@sites.google.com
&github berocl33, pompose and abstdis.
 1. v1Signing keys verify.
  <exec openssl pkcs7 -inform DER -print_certs -in [META-INF/RSACERTFILE] | openssl x509 -noout -pubkey | diff - [CMP2PUBKEY]
 2. v1Resign 
  <java com.android.apksigner.ApkSignerTool sign --in [APK/zip] --key [privkey] --cert [certfile] --out [APK/zip] --enable-v2-signing 