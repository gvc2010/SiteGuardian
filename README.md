# 🛡️ SiteGuardian

**SiteGuardian** é um scanner **open-source** de segurança para websites.  
O objetivo é oferecer uma ferramenta simples e acessível que identifique vulnerabilidades básicas, gere relatórios e ajude administradores a melhorar a segurança dos seus sistemas.

---

## 🔎 Funcionalidades (MVP)
- Verificação de **certificado SSL/TLS** (válido, expirado, ausente).  
- Coleta de **headers HTTP** (segurança, cookies, cache).  
- Identificação de tecnologias básicas (servidor, framework).  
- Exportação de relatório em **JSON/CSV**.  
- API simples com **FastAPI** para consulta via endpoint `/scan`.  

---

## 🚀 Roadmap (próximas etapas)
- [ ] Criar script inicial em Python para scanner passivo.  
- [ ] Adicionar endpoint `/scan` em FastAPI.  
- [ ] Implementar exportação para JSON/CSV.  
- [ ] Adicionar testes unitários.  
- [ ] Dockerizar a aplicação para deploy rápido.  
- [ ] Criar frontend em **TypeScript/React** para exibir relatórios.  
- [ ] Futuro: integração com APIs externas (Shodan, SecurityTrails).  

---

## 🛠️ Stack Tecnológica
- **Python 3.11+**
- **FastAPI** (API)  
- **Requests/HTTPX** (coleta de dados)  
- **Docker** (containerização)  
- **PostgreSQL** (opcional, para histórico de relatórios)  
- **TypeScript + React** (frontend futuro)  

---

## 📦 Como rodar localmente (MVP)
```bash
# Clonar o repositório
git clone https://github.com/seu-usuario/siteguardian.git
cd siteguardian

# Criar ambiente virtual
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

# Instalar dependências
pip install -r requirements.txt

# Rodar servidor FastAPI
uvicorn src.main:app --reload
