# Offline Android Content Blocker

Uma aplicação 100% offline e privacy-first para Android que bloqueia acesso a conteúdo adulto/pornográfico analisando o conteúdo da tela em tempo real usando AccessibilityService.

## Recursos

- ✅ **100% Offline**: Sem permissão de internet, todo processamento local
- ✅ **Privacy-First**: Sem coleta de dados, sem servidores externos
- ✅ **Bloqueio em Tempo Real**: Monitora conteúdo da tela via AccessibilityService
- ✅ **Detecção Baseada em Palavras-chave**: Lê palavras-chave diretamente dos elementos UI
- ✅ **Banco de Dados Criptografado**: Armazena lista negra com criptografia
- ✅ **Configurações Protegidas por PIN**: PIN de 4 dígitos para acessar configurações
- ✅ **Bloqueio de Desinstalação com Prazo**: Bloqueio temporário impossível de contornar até expiração

## Funcionalidade de Bloqueio de Desinstalação

O usuário pode ativar o **Device Admin** para:
- Definir um **período pré-configurado** (1 hora a 365 dias)
- **Impedir desinstalação** até que o período expire
- **Impossível contornar** até a data/hora de expiração
- PIN de confirmação para reativar o bloqueio

## Estrutura do Projeto

```
app/
├── src/main/
│   ├── java/com/example/contentblocker/
│   │   ├── accessibility/
│   │   │   └── BlockerAccessibilityService.kt
│   │   ├── deviceadmin/
│   │   │   └── ContentBlockerDeviceAdmin.kt
│   │   ├── database/
│   │   │   ├── AppDatabase.kt
│   │   │   ├── KeywordDao.kt
│   │   │   ├── KeywordEntity.kt
│   │   │   └── UninstallLockEntity.kt
│   │   ├── ui/
│   │   │   ├── MainActivity.kt
│   │   │   ├── SettingsActivity.kt
│   │   │   ├── PinActivity.kt
│   │   │   ├── UninstallLockActivity.kt
│   │   │   ├── BlockedOverlayActivity.kt
│   │   │   └── KeywordAdapter.kt
│   │   ├── utils/
│   │   │   ├── PinManager.kt
│   │   │   ├── KeywordMatcher.kt
│   │   │   ├── EncryptionUtils.kt
│   │   │   └── UninstallLockManager.kt
│   │   └── App.kt
│   ├── res/
│   │   ├── layout/
│   │   ├── values/
│   │   └── xml/
│   └── AndroidManifest.xml
└── build.gradle.kts
```

## Como Usar

1. Instalar aplicação
2. Ativar AccessibilityService
3. Definir PIN de 4 dígitos
4. (Opcional) Ativar bloqueio de desinstalação com prazo
5. Configurar palavras-chave bloqueadas

## Permissões

```xml
<uses-permission android:name="android.permission.BIND_ACCESSIBILITY_SERVICE" />
<uses-permission android:name="android.permission.BIND_DEVICE_ADMIN" />
```

**IMPORTANTE**: Esta app NÃO possui permissão INTERNET.
