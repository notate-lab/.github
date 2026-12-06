![notate-lab — Connected AI Infrastructure](./assets/notate-lab-banner.svg)

<p align="center">
  <strong>AIエージェント、クラウドプラットフォーム、言語モデルをつなぐ基盤技術。</strong><br/>
  <a href="#日本語">日本語</a> · <a href="#english">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AI%20Agents-Infrastructure-2563eb?style=flat-square" alt="AI Agents Infrastructure"/>
  <img src="https://img.shields.io/badge/Context-Engineering-0891b2?style=flat-square" alt="Context Engineering"/>
  <img src="https://img.shields.io/badge/MCP-Interoperability-7c3aed?style=flat-square" alt="MCP Interoperability"/>
  <img src="https://img.shields.io/badge/Runtime%20%26%20Serving-Compute-0f766e?style=flat-square" alt="Runtime and Serving"/>
</p>

---

# 日本語

## Connected AI Infrastructure

notate-labは、AIエージェント、コンテキストエンジニアリング、データ連携、モデル実行を支える基盤技術を研究・開発するプロジェクトである。

Microsoft 365、Azure、AWSなどの企業向けプラットフォーム、OpenAIやAnthropic Claudeなどの大規模言語モデル、多様なAIエージェントやデータソースが、それぞれの強みを生かして連携する環境を目指している。

コンテキストの検索・選択・整理・圧縮、異種データソースへのアクセス、モデルの実行制御、エージェントのサービングを通じて、AIシステム全体の能力と効率を高める。特定のモデルやクラウドに限定せず、ローカル、サーバー、クラウドを横断できる構成を重視する。

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 <a href="https://github.com/notate-lab/ContextBridge">ContextBridge</a></h3>
      <strong>Agent Memory &amp; Context Retrieval</strong><br/>
      Claude Code、Claude Cowork、GitHub Copilotの会話ログをSQLiteに集約。全文検索と意味検索を組み合わせ、MCP経由で過去の作業、判断、知識をエージェントが再利用できるようにする。
    </td>
    <td width="50%" valign="top">
      <h3>✂️ <a href="https://github.com/notate-lab/TokenCat">TokenCat</a></h3>
      <strong>Context Optimization &amp; Token Efficiency</strong><br/>
      AIエージェントのログやツール実行結果を分析し、重複や関連性、内容の種類に基づいてトークン削減の可能性を評価する。MCP連携にも対応する。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔄 <a href="https://github.com/notate-lab/MeshFox">MeshFox</a></h3>
      <strong>Distributed Data Synchronization</strong><br/>
      cr-sqlite（CRDT）を利用し、複数PCに分散したSQLiteデータの変更をマージする。OneDriveを介して端末間で変更情報を同期する。
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ <a href="https://github.com/notate-lab/onnxruntime-tmac-2bit-avx2">Runtime</a></h3>
      <strong>Efficient Model Execution</strong><br/>
      2-bit T-MACのAVX2カーネルをONNX Runtimeに組み込み、CPU環境での低ビット量子化モデルの効率的な実行を探求する。
    </td>
  </tr>
</table>

## Developing Direction

<table>
  <tr>
    <td width="64" align="center" valign="top">🚀</td>
    <td valign="top">
      <h3>Serving Engine</h3>
      <strong>AI Agent Runtime &amp; Serving Infrastructure</strong><br/>
      AIエージェントに特化した実行・サービング基盤を開発テーマとしている。コンテキスト処理、データソースへのアクセス、外部LLMとの接続、モデルやツールの実行制御を統合し、ローカル環境からサーバー、クラウドまで展開できるアーキテクチャを目指す。
      <br/><sub>Research &amp; development direction</sub>
    </td>
  </tr>
</table>

## Ecosystem & Architecture

notate-labが目指すのは、既存の企業システムやAIサービスと共存し、それらを横断して機能する構成である。以下は目標とする連携モデルの概念図であり、すべての接続が現時点で実装済みという意味ではない。

```mermaid
flowchart TB
    subgraph Platforms["Enterprise Platforms"]
        M365["Microsoft 365"]
        AZ["Microsoft Azure"]
        AWS["Amazon Web Services"]
    end

    subgraph Models["Language Models"]
        OAI["OpenAI"]
        CL["Anthropic Claude"]
        OTH["Other Models"]
    end

    subgraph NL["notate-lab Infrastructure"]
        CTX["Context Engineering"]
        DATA["Data Access & Integration"]
        RT["Runtime"]
        SE["Agent Serving Engine"]
    end

    AG["AI Agents & Applications"]

    Platforms --> DATA
    Models <--> SE
    DATA --> CTX
    CTX <--> SE
    RT <--> SE
    SE <--> AG
```

## Engineering Focus

- **Context Engineering** — コンテキストの検索、選択、関連付け、圧縮、再利用。
- **Agent Infrastructure** — エージェントの実行、ツール連携、状態・コンテキスト管理。
- **Runtime & Serving** — モデル実行とエージェント向けサービングの効率化。
- **Enterprise Integration** — Microsoft 365、Azure、AWSなど既存プラットフォームとの連携。
- **Interoperability** — MCPなどの標準インターフェースを通じたモデル、エージェント、データ間の接続。

## Development Philosophy

AIシステムの価値は、モデル単体の性能だけで決まるものではない。モデル、コンテキスト、データ、実行環境、エージェントが適切に連携することで、システム全体の能力が形づくられる。

notate-labは、それぞれの技術をつなぎ、組み合わせ、実運用に適したAIインフラストラクチャを探求する。

---

# English

## Connected AI Infrastructure

notate-lab is a research and development initiative building foundational technologies for AI agents, context engineering, data integration, and model execution.

We aim for an ecosystem in which enterprise platforms such as Microsoft 365, Azure, and AWS; large language models such as OpenAI and Anthropic Claude; and diverse agents and data sources work together, each contributing its strengths.

Our work spans context retrieval, selection, organization and compression, heterogeneous data access, model execution orchestration, and agent serving. We focus on architectures that can extend across local environments, servers, and cloud platforms without being tied to a particular model or cloud provider.

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 <a href="https://github.com/notate-lab/ContextBridge">ContextBridge</a></h3>
      <strong>Agent Memory &amp; Context Retrieval</strong><br/>
      Collects conversation logs from Claude Code, Claude Cowork, and GitHub Copilot in SQLite. Hybrid full-text and semantic search, exposed through MCP, lets agents reuse previous work, decisions, and knowledge.
    </td>
    <td width="50%" valign="top">
      <h3>✂️ <a href="https://github.com/notate-lab/TokenCat">TokenCat</a></h3>
      <strong>Context Optimization &amp; Token Efficiency</strong><br/>
      Analyzes AI agent logs and tool outputs to identify token-reduction opportunities based on redundancy, relevance, and content type. Also supports MCP integration.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔄 <a href="https://github.com/notate-lab/MeshFox">MeshFox</a></h3>
      <strong>Distributed Data Synchronization</strong><br/>
      Uses cr-sqlite (CRDT) to merge changes across SQLite databases on multiple PCs, synchronizing change data between devices through OneDrive.
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ <a href="https://github.com/notate-lab/onnxruntime-tmac-2bit-avx2">Runtime</a></h3>
      <strong>Efficient Model Execution</strong><br/>
      Integrates 2-bit T-MAC AVX2 kernels into ONNX Runtime to explore efficient execution of low-bit quantized models on CPU-based systems.
    </td>
  </tr>
</table>

## Developing Direction

<table>
  <tr>
    <td width="64" align="center" valign="top">🚀</td>
    <td valign="top">
      <h3>Serving Engine</h3>
      <strong>AI Agent Runtime &amp; Serving Infrastructure</strong><br/>
      A development direction for an execution and serving platform purpose-built for AI agents. The architecture aims to bring together context processing, data access, connections to external LLMs, and model and tool orchestration, with deployment options spanning local environments, servers, and cloud platforms.
      <br/><sub>Research &amp; development direction</sub>
    </td>
  </tr>
</table>

## Ecosystem & Architecture

Our goal is to build infrastructure that works across existing enterprise systems and AI services. The diagram below illustrates the intended integration model; it does not imply that every connection is already implemented.

```mermaid
flowchart TB
    subgraph Platforms["Enterprise Platforms"]
        M365["Microsoft 365"]
        AZ["Microsoft Azure"]
        AWS["Amazon Web Services"]
    end

    subgraph Models["Language Models"]
        OAI["OpenAI"]
        CL["Anthropic Claude"]
        OTH["Other Models"]
    end

    subgraph NL["notate-lab Infrastructure"]
        CTX["Context Engineering"]
        DATA["Data Access & Integration"]
        RT["Runtime"]
        SE["Agent Serving Engine"]
    end

    AG["AI Agents & Applications"]

    Platforms --> DATA
    Models <--> SE
    DATA --> CTX
    CTX <--> SE
    RT <--> SE
    SE <--> AG
```

## Engineering Focus

- **Context Engineering** — Retrieval, selection, association, compression, and reuse of context.
- **Agent Infrastructure** — Agent execution, tool integration, and state and context management.
- **Runtime & Serving** — Efficient model execution and serving infrastructure for AI agents.
- **Enterprise Integration** — Integration with established platforms such as Microsoft 365, Azure, and AWS.
- **Interoperability** — Connecting models, agents, and data through open interfaces such as MCP.

## Development Philosophy

The value of an AI system is not determined by model performance alone. It emerges from the effective coordination of models, context, data, execution environments, and agents.

notate-lab explores the infrastructure that connects and combines these components into practical systems for real-world use.
