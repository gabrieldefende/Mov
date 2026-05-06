# Mov+ - Aplicativo de Fitness

## 📱 Resumo do Sistema

### Finalidade
O **Mov+** é um aplicativo mobile desenvolvido em Flutter para auxiliar usuários no gerenciamento de treinos de musculação e atividades físicas. O app permite criar fichas de treino personalizadas, acompanhar o progresso semanal, executar treinos com cronômetro integrado e registrar histórico de atividades.

### Problema Resolvido
O aplicativo resolve a necessidade de:
- **Organização de treinos**: Criar e gerenciar múltiplas fichas de treino personalizadas
- **Acompanhamento de progresso**: Visualizar metas semanais e histórico de treinos concluídos
- **Orientação durante o treino**: Exibir exercícios com imagens/GIFs e cronômetro para controle de tempo
- **Motivação**: Sistema de metas semanais e indicadores visuais de progresso
- **Registro de atividades**: Histórico completo de treinos realizados com data, hora e duração

### Público-Alvo
- **Atletas e praticantes de musculação** que desejam organizar seus treinos
- **Iniciantes** que precisam de orientação durante os exercícios
- **Usuários que buscam** acompanhar seu progresso e manter consistência nos treinos
- **Pessoas interessadas** em melhorar sua rotina de exercícios físicos

---

## 🛠️ Tecnologias Utilizadas

### Framework e Linguagem
- **Flutter** (SDK >=3.0.0)
- **Dart**

### Backend e Banco de Dados
- **Firebase Authentication** - Autenticação de usuários (email/senha)
- **Cloud Firestore** - Banco de dados NoSQL em tempo real

### Bibliotecas Principais
- **firebase_core** (^2.32.0) - Integração com Firebase
- **firebase_auth** (^4.16.0) - Autenticação
- **cloud_firestore** (^4.15.8) - Banco de dados
- **percent_indicator** (^4.2.3) - Indicadores de progresso circular e linear
- **intl** (^0.20.2) - Formatação de datas e números
- **image_picker** (^1.0.7) - Seleção de imagens da galeria

### Plataformas Suportadas
- **Android** ✅
- **iOS** ✅

---

## 🚀 Como Instalar e Executar

### Requisitos

#### Software Necessário
1. **Flutter SDK** (versão 3.0.0 ou superior)
   - Instale seguindo o [guia oficial do Flutter](https://docs.flutter.dev/get-started/install)
   - Verifique a instalação: `flutter doctor`

2. **Dart SDK** (incluído com Flutter)

3. **Android Studio** ou **VS Code** com extensões do Flutter
   - Android Studio: [Download](https://developer.android.com/studio)
   - VS Code: Instale as extensões "Flutter" e "Dart"

4. **Android SDK** (para desenvolvimento Android)
   - Instalado via Android Studio

5. **Xcode** (apenas para desenvolvimento iOS no macOS)
   - Disponível na App Store (macOS)

6. **Conta Firebase** com projeto configurado
   - Acesse [Firebase Console](https://console.firebase.google.com/)

#### Dispositivo/Emulador
- **Emulador Android** configurado no Android Studio, OU
- **Dispositivo físico** com modo desenvolvedor ativado, OU
- **Simulador iOS** (apenas no macOS)

### Configuração do Firebase

#### 1. Criar Projeto no Firebase
1. Acesse [Firebase Console](https://console.firebase.google.com/)
2. Clique em "Adicionar projeto"
3. Siga o assistente para criar o projeto
4. Ative **Authentication** (método Email/Senha)
5. Ative **Cloud Firestore Database** (modo de produção ou teste)

#### 2. Configurar Android
1. No Firebase Console, vá em **Configurações do Projeto** > **Seus apps**
2. Adicione um app Android
3. Informe o nome do pacote: `br.com.fitnessapp.fitness_app`
4. Baixe o arquivo `google-services.json`
5. Coloque o arquivo em: `android/app/google-services.json`

#### 3. Configurar iOS (se necessário)
1. No Firebase Console, adicione um app iOS
2. Informe o Bundle ID: `br.com.fitnessapp.fitnessApp`
3. Baixe o arquivo `GoogleService-Info.plist`
4. Adicione ao projeto iOS via Xcode

#### 4. Configurar Firestore
1. No Firebase Console, vá em **Firestore Database**
2. Crie o banco de dados (modo de produção ou teste)
3. Configure as regras de segurança (para desenvolvimento, use regras permissivas):

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

4. **Criar Índices Compostos** (importante para consultas):
   - Vá em **Firestore Database** > **Índices**
   - Crie os seguintes índices:

   **Índice 1:**
   - Coleção: `user_history`
   - Campos: `userId` (Ascendente), `completedAt` (Ascendente)

   **Índice 2:**
   - Coleção: `user_history`
   - Campos: `userId` (Ascendente), `planId` (Ascendente), `completedAt` (Ascendente)

### Como Importar o Banco de Dados

O Firestore é um banco NoSQL que não requer importação tradicional. As coleções são criadas automaticamente quando o app é usado pela primeira vez. No entanto, você pode criar dados de exemplo:

#### Estrutura das Coleções

**1. Coleção `users`** (criada automaticamente no cadastro)
```json
{
  "fullName": "Nome do Usuário",
  "email": "usuario@email.com",
  "photoUrl": "",
  "weeklyGoal": 5,
  "currentPlanId": null,
  "createdAt": "timestamp"
}
```

**2. Coleção `custom_plans`** (criada ao criar fichas personalizadas)
```json
{
  "userId": "id_do_usuario",
  "planName": "Treino ABC",
  "planSubtitle": "Hipertrofia",
  "iconName": "person",
  "workouts": [
    {
      "dayName": "A",
      "workoutTitle": "Peito e Tríceps",
      "exercises": [
        {
          "name": "Supino Reto",
          "details": "3x10",
          "imageUrl": "assets/exercises/supino_reto.gif"
        }
      ]
    }
  ],
  "createdAt": "timestamp"
}
```

**3. Coleção `plan_templates`** (modelos prontos - opcional)
- Estrutura similar a `custom_plans`, mas sem `userId`

**4. Coleção `user_history`** (criada ao finalizar treinos)
```json
{
  "userId": "id_do_usuario",
  "planId": "id_do_plano",
  "workoutTitle": "Peito e Tríceps",
  "completedAt": "timestamp",
  "durationSeconds": 3600,
  "exercisesCount": 5
}
```

### Como Rodar a Aplicação

#### 1. Clonar/Obter o Projeto
```bash
# Se estiver em um repositório Git
git clone <url-do-repositorio>
cd Movplus
```

#### 2. Instalar Dependências
```bash
flutter pub get
```

#### 3. Verificar Configuração
```bash
flutter doctor
```

#### 4. Conectar Dispositivo/Emulador
- **Android**: Inicie o emulador ou conecte dispositivo via USB
- **iOS**: Inicie o simulador ou conecte dispositivo (apenas macOS)

#### 5. Executar o Aplicativo

**Android:**
```bash
flutter run
```

**iOS (apenas macOS):**
```bash
flutter run
```

**Executar em dispositivo específico:**
```bash
# Listar dispositivos disponíveis
flutter devices

# Executar em dispositivo específico
flutter run -d <device-id>
```

#### 6. Build para Produção

**Android (APK):**
```bash
flutter build apk --release
```

**Android (App Bundle):**
```bash
flutter build appbundle --release
```

**iOS:**
```bash
flutter build ios --release
```

---

## 📂 Estrutura do Projeto

```
Movplus/
├── android/          # Configurações Android
├── ios/              # Configurações iOS
├── lib/
│   ├── main.dart                    # Ponto de entrada
│   ├── firebase_options.dart         # Configurações Firebase
│   └── screens/                      # Telas do aplicativo
│       ├── login_screen.dart
│       ├── signup_screen.dart
│       ├── main_nav_screen.dart
│       ├── home_screen.dart
│       ├── create_plan_screen.dart
│       ├── plan_details_screen.dart
│       ├── workout_active_screen.dart
│       ├── history_screen.dart
│       ├── profile_screen.dart
│       ├── edit_profile_screen.dart
│       └── runs_cron_screen.dart
├── assets/
│   └── exercises/    # GIFs dos exercícios
├── pubspec.yaml      # Dependências do projeto
└── README.md         # Este arquivo
```

---

## 🔑 Funcionalidades Principais

- ✅ Autenticação de usuários (Login/Cadastro)
- ✅ Criação de fichas de treino personalizadas
- ✅ Visualização de modelos prontos
- ✅ Execução de treinos com cronômetro
- ✅ Acompanhamento de progresso semanal
- ✅ Histórico de treinos realizados
- ✅ Perfil do usuário com foto
- ✅ Cronômetro de corridas com cálculo de calorias
- ✅ Meta semanal configurável

---

## 📝 Notas Importantes

- ⚠️ **Chaves do Firebase**: As chaves de API estão expostas no código. Para produção, considere usar variáveis de ambiente.
- ⚠️ **Armazenamento de Imagens**: As fotos de perfil são armazenadas em Base64 no Firestore. Para produção, considere migrar para Firebase Storage.
- ⚠️ **Índices do Firestore**: Certifique-se de criar os índices compostos mencionados na seção de configuração.

---

## 👥 Desenvolvimento

Este projeto foi desenvolvido como parte de um trabalho acadêmico/profissional.

---

## 📄 Licença

Este projeto é privado e destinado a fins educacionais.
