🎮 GameReward Protocol
📌 Descrição

O GameReward Protocol é um protocolo descentralizado baseado em blockchain que implementa um sistema de recompensas para jogos digitais (GameFi).

O projeto permite que jogadores recebam recompensas em tokens, possuam itens digitais únicos (NFTs), participem de mecanismos de staking e influenciem decisões do sistema por meio de governança descentralizada (DAO).

🎯 Objetivo

Resolver limitações de jogos tradicionais, como:

Falta de propriedade real dos itens
Ausência de transparência nas recompensas
Centralização das decisões
⚙️ Tecnologias Utilizadas
Solidity ^0.8.x
Hardhat
OpenZeppelin
ethers.js
Chainlink (Oráculo)
Ethereum Sepolia Testnet
🧱 Arquitetura do Sistema

O sistema é composto pelas seguintes camadas:

Frontend Web3 → Interface do usuário
Smart Contracts → Lógica do sistema
Blockchain (Ethereum) → Execução e armazenamento
Oráculo (Chainlink) → Dados externos (preço ETH)
📜 Contratos Inteligentes
🪙 GameToken (ERC-20)

Token do sistema (GRT)

Funções:

Recompensa de jogadores
Uso em staking
Uso em governança
🖼️ GameNFT (ERC-721)

Representa itens únicos do jogo:

Espada 🗡️
Armadura 🛡️
Skin 🎭
💰 Staking

Permite que usuários depositem GRT para ganhar recompensas.

Regras:

Stake mínimo: 10 GRT
Recompensa baseada no tempo
Ajuste com preço do ETH (Chainlink)
🗳️ DAO (Governança)

Permite votação descentralizada:

Criação de propostas
Votação com tokens
Regra: 1 GRT = 1 voto
🌐 Oráculo (Chainlink)

Utilizado para obter o preço ETH/USD e ajustar recompensas do staking dinamicamente.

🚀 Deploy

Rede utilizada: Sepolia Testnet

📍 Endereços dos contratos
Token: [COLOCAR AQUI]
NFT: [COLOCAR AQUI]
Staking: [COLOCAR AQUI]
DAO: [COLOCAR AQUI]
🔗 Explorer
https://sepolia.etherscan.io/
🛠️ Como Executar o Projeto
1. Clonar repositório
git clone https://github.com/seu-usuario/gamefi-project.git
cd gamefi-project
2. Instalar dependências
npm install
3. Compilar contratos
npx hardhat compile
4. Rodar testes
npx hardhat test
5. Deploy na Sepolia
npx hardhat run scripts/deploy.js --network sepolia
🔐 Segurança

Foram aplicadas boas práticas de segurança:

Uso de OpenZeppelin
Proteção contra reentrancy
Controle de acesso (Ownable)
Solidity ^0.8.x (proteção contra overflow)
🧪 Auditoria

Ferramentas utilizadas:

Slither
Mythril
Hardhat

Resultado:
Nenhuma vulnerabilidade crítica identificada para o escopo do projeto acadêmico.

📄 Estrutura do Projeto
contracts/
scripts/
test/
👨‍💻 Autor

Projeto desenvolvido como atividade acadêmica de Web3.

📌 Observações

Este projeto foi desenvolvido para fins educacionais e não deve ser utilizado em ambiente de produção sem auditoria completa.
