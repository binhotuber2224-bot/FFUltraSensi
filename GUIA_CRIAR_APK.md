# 🚀 Guia Completo: Converter HTML em APK (Passo a Passo)

## ⚡ Método Mais Fácil - Usando Conversor Online (RECOMENDADO)

Este método é **100% gratuito** e **leva apenas 5 minutos**!

---

## 📋 Passo 1: Preparar o Arquivo HTML

1. **Você já tem o arquivo `index.html`** que foi criado para você
2. Este arquivo contém todo o aplicativo FF Ultra Sensi
3. Você vai usar este arquivo para criar o APK

---

## 🔧 Passo 2: Usar Conversor Online

### Opção A: Usando **Apache Cordova** (Melhor Opção)

**Pré-requisitos:**
- Node.js instalado (https://nodejs.org/)
- Terminal/Prompt de Comando

**Passos:**

1. **Instale o Cordova:**
```bash
npm install -g cordova
```

2. **Crie um novo projeto:**
```bash
cordova create FFUltraSensi com.ffsensi.overlay "FF Ultra Sensi"
cd FFUltraSensi
```

3. **Adicione a plataforma Android:**
```bash
cordova platform add android
```

4. **Copie o arquivo index.html:**
   - Copie o `index.html` que você recebeu
   - Cole em: `FFUltraSensi/www/index.html`
   - Sobrescreva o arquivo existente

5. **Compile o APK:**
```bash
cordova build android --release
```

6. **Pronto!** O APK está em:
```
FFUltraSensi/platforms/android/app/build/outputs/apk/release/app-release.apk
```

---

### Opção B: Usando **PhoneGap Build** (Mais Fácil, Online)

**Sem precisar instalar nada!**

1. **Acesse:** https://build.phonegap.com/

2. **Faça login** (crie conta grátis se necessário)

3. **Clique em "New App"**

4. **Selecione "Upload a .zip file"**

5. **Crie um ZIP com os arquivos:**
   - Coloque `index.html` na raiz
   - Coloque `config.xml` (veja abaixo)
   - Compacte em ZIP

6. **Faça upload do ZIP**

7. **Clique em "Build"** para Android

8. **Baixe o APK** quando ficar pronto (leva 1-2 minutos)

---

### Opção C: Usando **Capacitor** (Recomendado para Iniciantes)

**Pré-requisitos:**
- Node.js instalado

**Passos:**

1. **Instale Capacitor:**
```bash
npm install -g @capacitor/cli
```

2. **Crie novo projeto:**
```bash
mkdir FFUltraSensi
cd FFUltraSensi
npm init -y
```

3. **Instale dependências:**
```bash
npm install @capacitor/core @capacitor/android
npx cap init
```

4. **Copie o index.html:**
   - Crie pasta `www`
   - Coloque `index.html` dentro

5. **Adicione Android:**
```bash
npx cap add android
```

6. **Abra no Android Studio:**
```bash
npx cap open android
```

7. **No Android Studio:**
   - Clique em "Build" → "Build Bundle(s) / APK(s)" → "Build APK(s)"
   - Aguarde a compilação
   - APK em: `app/build/outputs/apk/debug/app-debug.apk`

---

## 📦 Arquivo config.xml (Para PhoneGap)

Se usar PhoneGap, crie um arquivo `config.xml`:

```xml
<?xml version='1.0' encoding='utf-8'?>
<widget id="com.ffsensi.overlay" version="1.0.0" xmlns="http://www.w3.org/ns/widgets" xmlns:cdv="http://cordova.apache.org/ns/1.0">
    <name>FF Ultra Sensi</name>
    <description>Overlay Flutuante para Free Fire</description>
    <author email="dev@ffsensi.com" href="https://ffsensi.com">FF Ultra Sensi</author>
    <content src="index.html" />
    <access origin="*" />
    <allow-intent href="http://*/*" />
    <allow-intent href="https://*/*" />
    <allow-intent href="tel:*" />
    <allow-intent href="sms:*" />
    <allow-intent href="mailto:*" />
    <allow-intent href="geo:*" />
    <platform name="android">
        <allow-intent href="market:*" />
        <preference name="Orientation" value="portrait" />
    </platform>
</widget>
```

---

## 📱 Instalação no Celular

Depois de ter o APK:

### Via Gerenciador de Arquivos (Mais Fácil):
1. Copie o `app-debug.apk` para o celular
2. Abra o Gerenciador de Arquivos
3. Procure pelo APK
4. Toque nele
5. Clique "Instalar"
6. Confirme as permissões

### Via ADB (Linha de Comando):
```bash
adb install app-debug.apk
```

---

## ✅ Checklist de Instalação

- [ ] Arquivo HTML preparado
- [ ] Ferramenta de conversão escolhida
- [ ] APK gerado com sucesso
- [ ] APK copiado para o celular
- [ ] Permissão "Instalar de fontes desconhecidas" ativada
- [ ] APK instalado no celular
- [ ] Permissão "Exibir sobre outros apps" concedida
- [ ] Aplicativo funcionando

---

## 🎮 Usando o Aplicativo

1. **Abra "FF Ultra Sensi"**
2. **Conceda permissão de overlay** (se solicitado)
3. **Abra o Free Fire**
4. **O painel aparecerá na lateral da tela**
5. **Ajuste sensibilidade, DPI e ative/desative funcionalidades**

---

## 🔧 Troubleshooting

| Problema | Solução |
|----------|---------|
| "npm não encontrado" | Instale Node.js: https://nodejs.org/ |
| "Cordova não encontrado" | Execute: `npm install -g cordova` |
| "APK não compila" | Verifique se o Java está instalado |
| "Arquivo não encontra" | Verifique o caminho do arquivo |
| "Permissão negada" | Ative "Instalar de fontes desconhecidas" |

---

## 💡 Dicas Importantes

1. **Escolha a Opção B (PhoneGap)** se não quer instalar nada no computador
2. **Escolha a Opção A (Cordova)** se quer mais controle
3. **Escolha a Opção C (Capacitor)** se quer a melhor experiência
4. **Sempre faça backup** do arquivo HTML original
5. **Teste no emulador** antes de instalar no celular real

---

## 📞 Suporte Rápido

**Erro ao compilar?**
- Verifique se tem Node.js instalado
- Verifique se tem Java instalado
- Limpe o cache: `npm cache clean --force`

**APK não instala?**
- Desinstale versão anterior
- Ative "Instalar de fontes desconhecidas"
- Reinicie o celular

**Overlay não aparece?**
- Ative "Exibir sobre outros apps"
- Reinicie o aplicativo
- Reinicie o celular

---

## 🎯 Resumo Rápido

```
1. Escolha um método de conversão
2. Siga os passos do método
3. Obtenha o arquivo APK
4. Instale no celular
5. Configure as permissões
6. Aproveite! 🎮
```

---

**Pronto para criar seu APK? Escolha um método acima e comece! 🚀**

FF Ultra Sensi v1.0.0
