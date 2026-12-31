<div align="center">

# venoyInvite

**Convites digitais para encontros especiais, com organização colaborativa.**

![HTML](https://img.shields.io/badge/HTML-4169E1?style=flat-square) ![Firebase](https://img.shields.io/badge/Firebase-111827?style=flat-square) ![Firestore](https://img.shields.io/badge/Firestore-4169E1?style=flat-square) ![Protótipo](https://img.shields.io/badge/Prot%C3%B3tipo-111827?style=flat-square)

Convite de piquenique com confirmação de presença, mural e lista do que cada pessoa vai levar.

[Convite](index.html) · [Painel do anfitrião](admin.html)

<img src="preview/inicial.jpg" alt="Página de abertura do convite" width="620" />

</div>

---

## Visão geral

Um convite de piquenique que aproxima anfitrião e convidados por uma experiência digital, reunindo confirmação de presença, mural e lista colaborativa.

| Recurso | Experiência |
| :--- | :--- |
| **Convite** | Página de apresentação do encontro. |
| **Confirmações** | Organização da lista de convidados. |
| **Colaboração** | Lista de itens e troca de mensagens. |

> Protótipo para testes: configure autenticação administrativa e regras de acesso antes de publicar ou utilizar dados pessoais.

## Antes de enviar o link

O anfitrião define os detalhes do encontro e a resposta do enigma. Quem recebe o convite confirma a presença, vê o que já está na lista e pode deixar um recado.

| [Convidados](preview/admin-convidados.png) | [Lista do piquenique](preview/admin-lista.png) |
| :---: | :---: |
| ![Confirmações](preview/admin-convidados.png) | ![Itens](preview/admin-lista.png) |

[Configurações do evento](preview/admin-inicial.png) · [Mural de mensagens](preview/admin-mensagem.png)

## Preparar uma cópia para teste

> O painel não implementa login de administrador. O enigma faz parte do convite. Antes de usar dados reais, implemente autenticação no painel e regras do Firestore que restrinjam as ações do anfitrião.

```sh
git clone https://github.com/paulovenoy/venoyInvite.git
cd venoyInvite

```

1. Crie um projeto de teste no [Firebase](https://console.firebase.google.com/), registre um app web, configure o Firestore e ative o login do Google.
2. Substitua `firebaseConfig` em **ambos** os arquivos HTML antes de abrir as páginas. Configure o domínio local para o login.
3. Confira as permissões do documento `configuracoes/geral` e das coleções `convidados`, `itens_piquenique` e `mensagens`. Teste com dados fictícios.
4. Execute `python -m http.server 8000 --bind 127.0.0.1`. Abra o [painel](http://localhost:8000/admin.html) e o [convite](http://localhost:8000/) em janelas separadas.

---

<div align="center">

**VENOY STUDIO · PAULO VENOY**

[Perfil](https://github.com/paulovenoy) · [Venoy Studio](https://venoystudio.online/) · [Instagram](https://instagram.com/paulovenoy)

</div>
