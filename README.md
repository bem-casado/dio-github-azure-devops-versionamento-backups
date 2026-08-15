# GitHub e Azure DevOps para Versionamento e Backups

Projeto desenvolvido como parte de um desafio prático da **DIO**, com o objetivo de documentar o uso do Git, GitHub e Azure DevOps para versionamento de código, colaboração e proteção dos arquivos de um projeto.

## Objetivo

Compreender como repositórios remotos e um fluxo de commits bem organizado ajudam a manter o histórico do projeto, recuperar versões anteriores, colaborar com outras pessoas e reduzir o risco de perda de trabalho.

## Conceitos explorados

- criação e configuração de repositórios Git;
- histórico de alterações por meio de commits;
- uso de branches para desenvolver mudanças com segurança;
- sincronização entre repositórios locais e remotos;
- colaboração por meio de pull requests;
- armazenamento remoto no GitHub e no Azure Repos;
- boas práticas de versionamento e backup.

## Fluxo de versionamento

```mermaid
flowchart LR
    A["Arquivos locais"] -->|git add| B["Área de preparação"]
    B -->|git commit| C["Histórico local"]
    C -->|git push| D["GitHub ou Azure Repos"]
    D -->|clone ou pull| E["Outros ambientes e colaboradores"]
```

Um fluxo básico pode ser executado com os comandos abaixo:

```bash
git init
git add README.md
git commit -m "Adiciona documentação do desafio"
git branch -M main
git remote add origin <URL-DO-REPOSITORIO>
git push -u origin main
```

## GitHub e Azure DevOps

As duas plataformas hospedam repositórios Git e mantêm uma cópia remota do histórico do projeto. A escolha depende do contexto e das ferramentas adotadas pela equipe.

| Recurso | GitHub | Azure DevOps |
| --- | --- | --- |
| Repositórios | GitHub Repositories | Azure Repos |
| Revisão de código | Pull Requests | Pull Requests |
| Automação | GitHub Actions | Azure Pipelines |
| Gestão de trabalho | Issues e Projects | Azure Boards |
| Ecossistema | Ampla comunidade open source | Forte integração com serviços Microsoft Azure |

## Versionamento não é o mesmo que backup

O Git registra mudanças e permite voltar a estados anteriores, enquanto o repositório remoto mantém outra cópia do projeto. Essa combinação aumenta a segurança, mas não substitui sozinha uma estratégia completa de backup.

Uma estratégia mais confiável deve considerar:

- repositório remoto atualizado com frequência;
- proteção da branch principal;
- revisão das alterações antes da integração;
- cópias em mais de um local quando o projeto for crítico;
- exportação ou espelhamento periódico do repositório;
- controle de acesso e autenticação em duas etapas;
- teste de restauração para confirmar que a cópia pode ser recuperada.

## Boas práticas aplicadas

- commits pequenos, frequentes e com mensagens claras;
- uso de `README.md` para registrar contexto, decisões e aprendizados;
- ausência de senhas, tokens e outros segredos no repositório;
- uso de `.gitignore` quando houver arquivos locais que não devem ser enviados;
- criação de branches para alterações que precisam ser revisadas;
- sincronização com o repositório remoto após mudanças relevantes.

## Principais aprendizados

- Um commit funciona como um ponto identificável no histórico e facilita a comparação ou restauração de mudanças.
- Branches isolam o desenvolvimento e reduzem o risco de alterar diretamente a versão estável.
- O repositório remoto favorece a colaboração e mantém uma cópia do histórico fora da máquina local.
- Pull requests tornam a revisão de código rastreável e ajudam a compartilhar conhecimento.
- GitHub e Azure DevOps utilizam Git, mas agregam recursos diferentes para planejamento, automação e integração de equipes.
- Um backup só é confiável quando existe uma política de retenção e o processo de restauração é validado.

## Possibilidades de aplicação

Esses conceitos podem ser utilizados em projetos individuais, trabalhos acadêmicos e ambientes profissionais para:

- construir um portfólio público;
- colaborar com equipes distribuídas;
- automatizar testes e entregas;
- auditar alterações no código;
- recuperar versões estáveis após uma falha;
- manter documentação e infraestrutura como código versionadas.

## Conclusão

O desafio reforçou que o versionamento vai além de armazenar arquivos: ele cria rastreabilidade, organiza a colaboração e permite evoluir um projeto com segurança. GitHub e Azure DevOps complementam o Git ao oferecer hospedagem remota, revisão de código, automação e ferramentas de gestão.

---

Desafio realizado para fins educacionais na plataforma [DIO](https://www.dio.me/).
