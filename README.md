# 🖥️ TI Suporte MedSênior

Sistema simples em **Java Swing** para abertura e gerenciamento de chamados de suporte técnico, desenvolvido para facilitar o dia a dia da equipe de TI.  

---

## 📌 Funcionalidades
- 📋 **Abrir chamados** com descrição do problema  
- 🔒 **Fechar chamados** já resolvidos  
- 🔎 **Filtrar chamados** por status (Abertos, Fechados ou Todos)  
- 💾 **Persistência em arquivo** (`chamados.txt`) – os dados não são perdidos ao fechar o sistema  
- 🖥️ Interface gráfica intuitiva em **Java Swing**  
- 📑 Menu de ajuda com informações do sistema  

---

## 🚀 Tecnologias Utilizadas
- **Java JDK 17+** (compatível com versões mais recentes do Java)  
- **Swing** para a interface gráfica  
- **Persistência em arquivo .txt** para salvar os chamados  

---

## ⚙️ Como Executar

1. **Clonar o repositório**  
   ```bash
   git clone https://github.com/seu-usuario/ti-suporte-medsenior.git
   cd ti-suporte-medsenior
   ```

2. **Compilar o projeto**  
   ```bash
   javac TISuporteMedSenior.java
   ```

3. **Executar o sistema**  
   ```bash
   java TISuporteMedSenior
   ```

---

## 📂 Estrutura do Projeto
```
📦 ti-suporte-medsenior
 ┣ 📜 TISuporteMedSenior.java   # Código principal
 ┣ 📜 chamados.txt              # Base de dados simples (criado após execução)
 ┗ 📜 README.md                 # Documentação do projeto
```

---

## 🛠️ Melhorias Futuras
- Exportar relatórios de chamados em PDF/Excel  
- Login de usuários (TI e colaboradores)  
- Integração com banco de dados (MySQL/PostgreSQL)  
- Versão Web (Spring Boot + Angular)  

---

## 📄 Licença
Este projeto é de uso **educacional e corporativo interno**.  
Sinta-se à vontade para modificar e evoluir de acordo com as necessidades da sua equipe.  
