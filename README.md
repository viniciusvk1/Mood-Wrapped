# 🎵 Mood Wrapped – Seu Humor Musical com Spotify

## 📖 Descrição

O **Mood Wrapped** é um projeto em **Java + Spring Boot** que se conecta à **Spotify Web API** para analisar o histórico de músicas do usuário e calcular o “humor musical” com base na **valência** (felicidade) de cada faixa.

O objetivo é criar uma experiência parecida com o **Spotify Wrapped**, mas focada exclusivamente na **vibe/humor ao longo do tempo**.

---

## ❓ O que é Valência (Valence)

**Valência** (ou *valence*) é uma métrica de análise de áudio fornecida pelo **Spotify** que indica o **“humor emocional”** de uma faixa.

O valor varia de **0.0 a 1.0**:

- **Próximo de 0.0** → músicas com emoções **tristes, sombrias ou tensas** (ex.: faixas melancólicas, introspectivas ou pesadas).  
- **Próximo de 1.0** → músicas com emoções **felizes, animadas e positivas** (ex.: pop dançante, samba, músicas de festa).

> ⚠️ **Importante:** a valência **não mede se a música é boa ou ruim**, mas sim a **sensação emocional que ela transmite**.

---

## 💡 Funcionalidades

- **Login com Spotify (OAuth2)** – Autenticação do usuário via conta Spotify.  
- **Histórico de Reprodução** – Puxar as últimas músicas ouvidas.  
- **Análise de Humor** – Calcular a valência de cada música e interpretar o humor (triste, neutro, feliz).  
- **Média por Período** – Agrupar e calcular médias de valência por:
  - Últimas 24h (humor diário)
  - Últimos 7 dias (humor semanal)
  - Últimos 30 dias (humor mensal)  
- **Frontend simples com Thymeleaf** – Visualizar dados de humor direto em páginas HTML renderizadas pelo Spring Boot.  
- **Wrapped Anual (futuro)** – Resumo do ano mostrando como o humor musical do usuário variou.

---

## 🛠️ Stack Tecnológica

### Backend:
- Java 17+  
- Spring Boot  
- Spring Web  
- Spring Security + OAuth2 Client (login com Spotify)  
- Spring Boot Starter Thymeleaf  
- Jackson  
- HttpClient 5  
- PostgreSQL (armazenamento do histórico – na 1ª versão)

### Frontend (1ª versão – testes)
- Thymeleaf (templates dinâmicos)  
- Bootstrap (CSS rápido para layout)

### Frontend (futuro)
- React + Vite  
- TailwindCSS  
- Recharts ou Chart.js

---

## 📡 Endpoints Planejados

| Método | Endpoint | Descrição |
|--------|---------|-----------|
| GET    | `/auth/login` | Redireciona para login no Spotify |
| GET    | `/auth/callback` | Recebe o token do Spotify (OAuth2) |
| GET    | `/spotify/recent` | Retorna últimas músicas ouvidas |
| GET    | `/spotify/mood/daily` | Retorna média de valência do último dia |
| GET    | `/spotify/mood/weekly` | Retorna média de valência da última semana |
| GET    | `/spotify/mood/monthly` | Retorna média de valência do último mês |
| GET    | `/spotify/mood/wrapped` | Retorna resumo do ano (humor musical) |
| GET    | `/ui/mood` | Página HTML Thymeleaf com resumo do humor |

---

## 🚀 Como Rodar o Projeto

### 1️⃣ Clonar o repositório
```bash
git clone https://github.com/seu-usuario/mood-wrapped.git
cd mood-wrapped
```

### 2️⃣ Configurar variáveis de ambiente

Crie um arquivo `.env` ou utilize `application.yml` com suas credenciais do Spotify:

```yaml
spotify:
  client-id: SEU_CLIENT_ID
  client-secret: SEU_CLIENT_SECRET
  redirect-uri: http://localhost:8080/auth/callback
```
### 3️⃣ Rodar a aplicação

```bash
./mvnw spring-boot:run
```

### 4️⃣ Acessar a interface

```bash
Abra no navegador:
http://localhost:8080/ui/mood
```
## 🎨 Próximos Passos

- Implementar o fluxo completo de autenticação **OAuth2**.  
- Criar persistência dos dados com **PostgreSQL**.  
- Exibir as últimas músicas e suas valências em uma página **Thymeleaf**.  
- Calcular médias de valência por período e exibir em **tabelas e gráficos** (Bootstrap + Chart.js).  
- Evoluir o frontend para **React** com **Vite** e **TailwindCSS**.  
- Implementar a versão **“Wrapped Anual”** com gráficos detalhados de humor musical.  

---

## 🔗 Referências

- [Spotify Web API Documentation](https://developer.spotify.com/documentation/web-api/)  
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)  
- [Thymeleaf Documentation](https://www.thymeleaf.org/documentation.html)  
- [Bootstrap](https://getbootstrap.com/)  
- [Chart.js](https://www.chartjs.org/)  
