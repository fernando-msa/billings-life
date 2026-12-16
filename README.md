<div align="center">

# 🌸 Billings Life

### Método de Ovulação Billings (MOB) — registro clínico, alertas de fertilidade e análise de muco por IA

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=flat-square&logo=google&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20evolu%C3%A7%C3%A3o-orange?style=flat-square)

</div>

---

> ⚠️ **Aviso:** o Billings Life é uma ferramenta de **registro e apoio**, não um dispositivo médico. Não substitui acompanhamento profissional nem deve ser usado isoladamente como método contraceptivo. As análises por IA são sugestões, não diagnóstico.

---

## 🌱 Sobre

O **Billings Life** é um aplicativo clínico para registro do **Método de Ovulação Billings (MOB)**: acompanhamento diário das observações, alertas de fertilidade personalizados, gráficos de ciclo, prontuário clínico exportável e **análise inteligente de muco cervical** assistida por IA.

O objetivo é digitalizar um processo hoje feito em papel/planilha, dando à usuária uma visão clara do seu ciclo e um histórico organizado para levar ao profissional de saúde.

---

## ✨ Funcionalidades

- 📅 **Calendário de ciclo** com registro diário das observações (`CycleCalendar`, `DailyLogModal`)
- 🟡 **Gráfico de selos (StampChart)** no padrão do método Billings
- 🔔 **Alertas de fertilidade** personalizados (`FertilityAlertBanner`) e lembretes diários
- 🤖 **Análise de muco por IA** (`MucusAIAnalyzer`) e **chatbot** de dúvidas (`BillingsChatbot`), via **Google Gemini**
- 📈 **Dashboard de análise** de ciclos com gráficos (`CycleAnalysisDashboard`, Recharts)
- 📋 **Prontuário clínico exportável** (`ClinicalRecordView`)
- ☁️ **Backup automático** e sincronização com **Google Drive** (`AutoBackupManager`, `GoogleDriveSyncModal`)
- 📚 **Guia educacional** do método (`EducationalGuide`, `OnboardingIntroSlides`)
- 📱 Interface **mobile-first** (navegação inferior, drawer, tema)

---

## 🧱 Stack

- **Frontend:** React 19 + Vite + TypeScript + TailwindCSS + Recharts + lucide-react + Motion
- **Backend:** Express (Node) — camada servidor para a API do **Google Gemini** (`@google/genai`), com *fallback* entre modelos para resiliência a indisponibilidade
- **Dados & sync:** Firebase + Google Drive

---

## 🏗️ Arquitetura

```
┌──────────────────────────┐        ┌───────────────────────────┐
│   Cliente (React/Vite)    │        │   Servidor (Express)      │
│   PWA mobile-first        │  HTTP  │   /api → Google Gemini    │
│   registros · gráficos ───┼───────▶│   (fallback de modelos)   │
│   prontuário · chatbot    │        └───────────────────────────┘
└─────────────┬────────────┘
              │
      ┌───────▼────────┐        ┌──────────────────┐
      │ Firebase        │◀──────▶│ Google Drive     │
      │ (dados/estado)  │        │ (backup/sync)    │
      └─────────────────┘        └──────────────────┘
```

---

## 🚀 Como rodar

Pré-requisitos: **Node.js 20+**, uma **chave da API do Google Gemini** e um projeto **Firebase**.

```bash
# 1) dependencias
npm install

# 2) variaveis de ambiente
cp .env.example .env
# configure GEMINI_API_KEY e as credenciais do Firebase no .env

# 3) ambiente de desenvolvimento (Vite + Express)
npm run dev

# build de producao
npm run build
npm start
```

---

## 📂 Estrutura

```
server.ts              # servidor Express + cliente Gemini (fallback de modelos)
src/
├── components/        # UI (calendário, gráfico de selos, chatbot, prontuário, modais…)
├── types/             # tipos TypeScript do domínio (ciclo, registro, observação)
└── utils/             # funções de cálculo e apoio
metadata.json          # metadados do app
```

---

## 🔒 Privacidade

O app lida com **dados de saúde reprodutiva**, que são sensíveis:

- As observações ficam no dispositivo/Firebase da própria usuária; o backup é opcional e vai para o **Google Drive dela**.
- A **análise de muco e o chatbot** enviam o texto da observação para a **API do Google Gemini** processar — nenhum dado é enviado a terceiros além disso.
- Nenhuma credencial fica embutida no repositório (ver `.env.example`).

---

## 📄 Licença

Defina uma licença para o projeto (ex.: MIT) adicionando um arquivo `LICENSE`.
