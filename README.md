# Pudimcoin Pool UI

Interface web leve com suporte a **PWA** (instalável no celular) para o backend [`pudimcoin/miningcore`](https://github.com/pudimcoin/miningcore), derivada do [`bitweb-project/miningcore-ui`](https://github.com/bitweb-project/miningcore-ui).

---

## Recursos

- Estatísticas da pool em tempo real via WebSocket
- Lista de blocos com status (confirmado / pendente / órfão)
- Painel **Meu Minerador** (saldo, workers, pagamentos e configuração de saque)
- Gerador de comando para mineração `Scrypt`
- Página interativa de documentação da API (`/api.html`)
- Idiomas: **Português** (padrão) e **Inglês**
- Tema **Claro / Escuro / Automático**
- PWA instalável, sem build step (HTML/CSS/JS puro + Bootstrap 5 local)

---

## Como subir junto com o Miningcore

O `docker-compose.yml` do repositório [`pudimcoin/miningcore`](https://github.com/pudimcoin/miningcore) já sobe esta interface automaticamente via Nginx com proxy para `/api/` e `/notifications`.

```bash
mkdir -p ~/pudim-pool && cd ~/pudim-pool
git clone https://github.com/pudimcoin/miningcore.git
git clone https://github.com/pudimcoin/miningcore-ui.git

cd ~/pudim-pool/miningcore
cp .env.example .env
cp examples/pudimcoin_pool.json config.json
# edite .env e config.json com suas senhas e o endereço limpo da pool

docker compose up -d --build
```

Acesse em `http://SEU_IP:8080` (ou a porta definida em `POOL_UI_PORT` no `.env`).

Para atualizar a interface depois:

```bash
cd ~/pudim-pool/miningcore-ui
git pull
```

---

## Estrutura

```
website/
├── index.html                  # SPA principal
├── api.html                    # Documentação da API
├── manifest.json               # Manifesto PWA
├── sw.js                       # Service worker
└── assets/
    ├── css/                    # pool.css, bootstrap.min.css, all.min.css
    ├── js/                     # pool.js, multilangpool.js (PT/EN), docs.js, theme.js
    ├── images/                 # pudim-icon-128.png, pudim-icon-256.png
    └── webfonts/
```

---

## Licença

MIT — veja [LICENSE](LICENSE). Créditos ao [`bitweb-project/miningcore-ui`](https://github.com/bitweb-project/miningcore-ui).
