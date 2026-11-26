# Zentrya Loans — Windows (Electron)

## Probar
    npm install
    npm start

## Crear instalador
    npm run dist        -> dist/Zentrya-Loans-Setup-1.0.0.exe
(En Windows, o con GitHub Actions: .github/workflows/build-exe.yml)

## Impresora
- Bluetooth, USB y Serial: el selector de dispositivos de la app (ventana "Impresoras USB"/Bluetooth). Permisos concedidos solo al origen de la app.
- Impresoras instaladas en Windows (USB/red): botón "Impresora de Windows" (impresión RAW por el spooler).
- WiFi/red local: IP + puerto 9100.

## Notas
- El instalador no está firmado: Windows SmartScreen mostrará "Más información > Ejecutar de todos modos".
- Instalación por usuario (sin administrador).
- No probado en un Windows real ni con impresoras físicas.
