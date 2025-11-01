# Gmail OAuth Flow – Übersicht

Dieses Diagramm zeigt, wie dein lokales Programm, der Browser und Googles OAuth-Server
beim erstmaligen Login zusammenarbeiten.  
Ziel: Dein Programm erhält ein **Access Token** und ein **Refresh Token**, um später
automatisch Mails abrufen zu können.

```mermaid
sequenceDiagram
    participant P as Dein Programm (lokal)
    participant B as Browser
    participant G as Google OAuth Server

    Note over P: 1️⃣ Startet Login-Prozess
    P->>B: Öffne URL zu Google mit client_id,<br/>redirect_uri=http://localhost:5000
    Note over B: Browser zeigt Login- & Consent-Dialog

    B->>G: Nutzer loggt sich ein<br/>und erlaubt Zugriff (Gmail readonly)
    G-->>B: Redirect auf http://localhost:5000/?code=XYZ
    Note over B: Browser führt Redirect lokal aus

    B->>P: HTTP-Request mit ?code=XYZ<br/>(an localhost:5000)
    P->>G: Tausche code gegen Tokens<br/>(POST /token)
    G-->>P: access_token + refresh_token

    Note over P: Speichert Tokens sicher<br/>(refresh_token für Dauerbetrieb)
    Note over P: Ab jetzt: alle 15 Minuten Access-Token erneuern<br/>und Gmail-API aufrufen
