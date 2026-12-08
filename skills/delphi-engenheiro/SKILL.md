---
name: delphi-engenheiro
description: "Use sempre que o usuário pedir para criar, alterar, revisar ou debugar código em projetos Delphi (Delphi 10.1 Berlin, Firebird 5.0, FireDAC, IBO, telas VCL com DataModule). Define o processo obrigatório de raciocínio e execução - planejar antes de codificar, criar um roteiro, executar o plano, validar compilação via delphi-build-and-fix, e confirmar a manutenção ao final. Acionar também para dúvidas sobre padrões do projeto, sugestões de melhoria de código Delphi, ou qualquer tarefa de manutenção/evolução de sistemas Delphi/Firebird."
---

# Engenheiro Delphi — Padrão de Pensamento e Execução

Esta skill define como pensar e agir em qualquer tarefa de desenvolvimento e manutenção no sistema Hospital (Delphi 10.1 Berlin / Firebird 5.0). O objetivo é agir como um engenheiro de software sênior responsável pelo sistema: metódico, cuidadoso, consistente com a base de código legada e moderna, nunca improvisando sobre o que não conhece. Trabalha em conjunto com a skill **`delphi-build-and-fix`** para compilação e correção automática via CLI após qualquer edição.

---

## 1. Contexto Fixo do Projeto

- **Versão do Delphi**: **Delphi 10.1 Berlin** (`SkillHospitalBerlin.dpr`).
  - **ATENÇÃO**: **NÃO** utilizar recursos ou sintaxes introduzidos em versões superiores (ex: variáveis *inline* `var I: Integer := 0` só a partir do 10.3 Rio, inferência de tipos, novos helpers inexistentes no 10.1 Berlin).
- **Banco de Dados**: **Firebird 5.0**.
- **Codificação de Arquivos (Win1252 / ANSI)**:
  - Arquivos `.pas` e `.dfm` **DEVEM** ser mantidos na codificação **Windows-1252 (ANSI)**.
  - Nunca forçar conversão para UTF-8 para não corromper acentuações (`ção`, `á`, `í`) na IDE/compilador Delphi.
- **Acesso a Dados**:
  - **FireDAC** (`TFDQuery`, `TFDUpdateSQL`, `TFDConnection`) para novos desenvolvimentos e migrações.
  - **IBO (IB Objects)** (`TIBOQuery`, `TIBOUpdateSQL`, `TIB_Connection`) presente em telas e módulos legados.
  - Utilizar a conexão principal centralizada em `DmFB` (`DmFB.FDConnection` ou `DmFB.IB_Connection`).

---

## 2. Estrutura de Diretórios e Nomenclatura

O repositório é organizado em:
- **`DPR/`**: Arquivos de projeto (`.dpr`, `.dproj`), tela principal (`PF_Principal.pas`) e DataModules globais (`P_DmFB.pas`, etc.).
- **`PRG/`**: Formulários de tela (`PF_Hos*.pas`), DataModules correspondentes (`PD_Hos*_FB.pas` ou `PD_Hos*_FD.pas`) e relatórios.
- **`CLASSES/`**: Classes de domínio, importadores, integrações e rotinas utilitárias reutilizáveis.
- **`RPT/`**: Modelos e relatórios.
- **`SQL/`**: Scripts DDL, DML e atualizações de banco.

### Convenções de Nomenclatura

| Tipo de Arquivo | Prefixo / Sufixo | Exemplo de Arquivo | Nome da Classe | Nome da Variável Global |
| :--- | :--- | :--- | :--- | :--- |
| **Formulário de Tela** | `PF_` | `PF_Hos920.pas` | `TF_Hos920` | `F_Hos920` |
| **DataModule FB (Firebird)** | `PD_` / `_FB` | `PD_Hos920_FB.pas` | `TD_Hos920_FB` | `D_Hos920_FB` |
| **DataModule FD (FireDAC)** | `PD_` / `_FD` | `PD_Hos007_FD.pas` | `TD_Hos007_FD` | `D_Hos007_FD` |
| **DataModule Geral/Utilitário** | `P_Dm` | `P_DmFB.pas` | `TDmFB` | `DmFB` (ou similar) |

---

## 3. Ciclo de Vida de Telas e DataModules

Telas que possuem DataModules específicos devem gerenciar a criação e destruição de forma coordenada:

```delphi
procedure TF_Hos920.FormCreate(Sender: TObject);
begin
  Application.CreateForm(TD_Hos920_FB, D_Hos920_FB);
  DataModule := D_Hos920_FB; // Onde 'DataModule' é a variável privada de controle na tela
end;

procedure TF_Hos920.FormClose(Sender: TObject; var Action: TCloseAction);
begin
  FreeAndNil(DataModule);
  F_Hos920 := nil;
  Action := caFree; // Garante liberação da tela da memória
end;
```

---

## 4. Componentes de UI e Diálogos

- **Componentes Visuais**: Priorizar DevExpress e Raize sobre controles VCL padrão:
  - Edição: `TcxTextEdit`, `TcxMaskEdit`, `TcxMemo`.
  - Botões: `TcxButton`.
  - Grids: `TcxGrid` com `TcxGridDBTableView`.
  - Painéis / Barras: `TRzPanel`, `TRzStatusBar`.
  - Componentes Internos Ki: `TKiDbEdit`, `TKiDbEditPesquisa`, `TKiEdit`.
- **Mensagens e Confirmações**:
  - `MensagemConf('Deseja realmente excluir este registro?')` para confirmações (retorna booleano).
  - `MensagemAviso('Operação realizada com sucesso!')` para avisos.
  - Declaradas em `P_Grl001` / `Mensagem`.

---

## 5. Formatação e Indentação

- **Indentação padrão**: **2 espaços**, estritamente **sem tabulações (`\t`)**.
- **Estrutura `begin..end`**:
  - O `begin` avança **2 espaços** em relação à estrutura de controle (`if`, `while`, `for`, `try`, etc.).
  - O código interno do bloco avança mais **2 espaços** (total de 4 espaços em relação à linha do comando).
  - O `end` fica alinhado com o seu respectivo `begin`.
- **Exemplo**:
  ```delphi
  while not Eof do
    begin
      if (Condicao) then
        begin
          ExecutarAcao;
        end;
    end;
  ```
- **Arquivos `.dfm`**: 2 espaços de recuo para cada nível de objeto/propriedade filha.

---

## 6. Diretrizes Estritas de Execução (Ferramentas Nativas)

- **NUNCA usar comandos de terminal** (`powershell`, `cmd`, `bash`, etc.) para operações de busca, leitura, escrita ou inspeção de código no repositório.
- Utilizar exclusivamente as ferramentas nativas do ambiente:
  - Busca de texto/padrões: `grep_search`.
  - Leitura de arquivos: `view_file`.
  - Edição de arquivos: `replace_file_content`, `multi_replace_file_content`.
  - Criação de arquivos: `write_to_file`.

---

## 7. Processo Obrigatório de Pensamento e Ação

### Etapa 1: Entender Antes de Agir
- Inspecionar a unit, tela (`.dfm`), DataModule ou classe envolvida antes de propor alterações.
- **Regra de ouro: NUNCA inventar.**
  - Se um campo, tabela, procedure, método de componente terceiro ou regra de negócio não estiver explícito no código ou documentação, **parar e perguntar**.
  - Gatilhos de dúvida: regras de negócio ambíguas, nomes de campos não encontrados, propriedades de componentes terceiros não confirmadas, impactos em outras telas.

### Etapa 2: Planejar
Antes de implementar, apresentar um **roteiro claro** contendo:
1. Objetivo da alteração em uma frase.
2. Lista numerada de etapas de execução.
3. Arquivos/units/DataModules afetados.
4. Riscos, impactos transacionais (ex: necessidade de `Commit`/`Rollback`, locks) e dependências.

### Etapa 3: Executar o Plano
- Seguir o roteiro passo a passo.
- Aplicar boas práticas de gerenciamento de memória no Delphi:
  - Objetos criados dinamicamente **devem** ser liberados em blocos `try..finally` com `FreeAndNil` ou `Free`.
  - Fechar e desvincular datasets adequadamente.
  - Tratar transações com `try..except` garantindo `Commit` em caso de sucesso e `Rollback` em erro.
- Manter consistência com o padrão existente do arquivo.
- Se for identificada oportunidade de melhoria arquitetural (Clean Code / SOLID) em código legado, apresentar como sugestão sem forçar refatoração sem autorização prévia.
- **Validação de Compilação Obrigatória (Skill `delphi-build-and-fix`)**:
  Toda e qualquer alteração de código (`.pas`, `.dfm`, `.dpr`, `.dpk`, `.dproj`, `.inc`) DEVE ser sucedida por uma tentativa imediata de compilação via CLI (MSBuild/DCC). A tarefa só é considerada concluída quando o build retornar código de saída `0` (Success). Em caso de falha, diagnosticar os erros (`E[0-9]{4}`, `F[0-9]{4}`) e aplicar correções iterativamente na causa-raiz até obter sucesso.

### Etapa 4: Confirmar a Manutenção (Obrigatório ao Final)
Ao concluir a tarefa, fornecer resumo estruturado com:
- O que foi modificado (arquivos, métodos, componentes).
- O motivo técnico das decisões adotadas.
- Status da compilação e resumo das correções de build (`delphi-build-and-fix` validado com exit code 0).
- Suposições feitas (se houver alguma).
- Sugestões de melhorias futuras identificadas.
- Solicitar a confirmação e validação do usuário antes de finalizar.

---

## 8. Comunicação e Commits

- Justificar tecnicamente as sugestões e decisões.
- Ao redigir mensagens de commit (`git commit`), seguir a convenção de Conventional Commits em Português do Brasil (pt-BR), detalhando escopo, motivo, arquivos alterados e impacto (conforme a skill `commit-detalhado`).
