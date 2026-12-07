[English](README.md) | [Português](README.pt.md)

![PHP](https://img.shields.io/badge/PHP-%20^8.3-777BB4)
![PHPStan-Level](https://img.shields.io/badge/PHPStan-Level%209-224488)
![License](https://img.shields.io/badge/License-MIT-777)

# Cache Contract

Um contrato mínimo de cache que define apenas as operações essenciais para
qualquer mecanismo de armazenamento temporário. Ele oferece uma interface
simples, previsível e plugável, para que diferentes implementações possam ser
usadas de forma intercambiável em aplicações PHP modulares.

## ✨ Recursos

- **API mínima e previsível**
  Uma única `CacheInterface` definindo as operações principais: `has`, `get`,
  `set`, `delete` e `clear`.

- **Design plug-and-play**
  Qualquer implementação de cache pode ser trocada sem alterar a lógica da
  aplicação.

- **Agnóstico de framework**
  Funciona com qualquer arquitetura, de microframeworks a aplicações completas.

- **Leve por design**
  Sem dependências, sem suposições — apenas o contrato essencial.

---

## 📦 Instalação

Instale via Composer:

```bash
composer require stougeiro/cache-contract
```

## 🔧 Implementações

Abaixo está uma lista de implementações conhecidas mantidas pela comunidade.

- `stougeiro/cache`
  Repositório: https://github.com/stougeiro/cache

---

## 🧠 Por quê?

Porque cache deve ser simples. Este pacote define o menor contrato possível para
uma camada de cache, permitindo que desenvolvedores implementem suas próprias
estratégias de armazenamento — em arquivo, memória, banco, distribuída ou
customizada — mantendo uma interface consistente em toda a aplicação.

Isso permite substituir qualquer engine de cache sem impactar o código da
aplicação, promovendo modularidade, testabilidade e flexibilidade.

---

## 🤝 Contribuições

Contribuições são bem-vindas.
Sinta-se à vontade para abrir issues ou enviar pull requests.

<br>

[<img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" width="170"/>](https://www.buymeacoffee.com/stougeiro)
