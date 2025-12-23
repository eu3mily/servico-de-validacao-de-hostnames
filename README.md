# servico-de-validacao-de-hostnames
O objetivo deste projeto é projetar e implementar um serviço de validação de hostnames com integração oracle que possa ser usado com segurança. Meu grupo o nomeou de "who whosts". O serviço valida um ou vários hostnames contra uma lista de permissões (whitelist), opcionalmente faz “probe” neles, e expõe uma API clara para um cliente frontend.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Estrutura de Arquivos
projeto/
├── app.py                    # Backend FastAPI integrado
├── requirements.txt          # Dependências
├── .env.template            # Template de configuração
├── .env                     # Suas credenciais (não commitar!)
│
├── DAL/
│   ├── __init__.py
│   ├── whitelist_db.py      # Camada de abstração BD (Oracle + SQLite)
│   ├── load_hostnames.py    # Script para popular SQLite
│   ├── hostnames.txt        # Lista de hostnames (SQLite)
│   └── hostnames.db         # Database SQLite (gerado)
│
├── templates/
│   └── index.html           # Frontend
│
└── static/
    ├── css/
    │   └── style.css
    └── js/
        └── app.js

----> Uso
Iniciar o servidor
bashpython app.py
Acesse: http://127.0.0.1:5000
API Endpoints
POST /api/check
bashcurl -X POST http://127.0.0.1:5000/api/check \
  -H "Content-Type: application/json" \
  -d '{"hostname": "example.com"}'
GET /api/check
bashcurl "http://127.0.0.1:5000/api/check?hostname=example.com"
GET /api/history
bashcurl "http://127.0.0.1:5000/api/history?limit=10"
GET /api/stats
bashcurl "http://127.0.0.1:5000/api/stats"

----> Fluxo de Verificação
1. Validação básica (caracteres, vazio)
   ↓
2. Cache (se encontrado, retorna)
   ↓
3. Whitelist
   ├─ Match exato → Permitido
   ├─ Wildcard query (*.exemplo.com) → Lista matches
   └─ Wildcard match (hostname corresponde a *.algo.com) → Permitido

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


   ↓
3. Probing (se permitido)
   ├─ DNS resolution
   └─ HTTP HEAD request
   ↓
4. Resultado
   ├─ Atualiza cache
   └─ Salva histórico
