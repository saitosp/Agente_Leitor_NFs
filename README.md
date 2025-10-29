# 📄 Sistema de Extração de Dados de Notas Fiscais Brasileiras

Sistema modular de agentes de IA usando **LangGraph** e **Groq API (Llama 4)** para processar e extrair dados estruturados de notas fiscais brasileiras.

## ✨ Funcionalidades

- 🤖 **Time de Agentes Modulares** com LangGraph:
  - **Agente de Classificação**: Identifica tipo de nota fiscal (NFe, NFCe, SAT, CTe, NFSe)
  - **Agente de Extração**: Extrai dados estruturados usando OCR e IA
  - **Agente de Validação**: Valida documentos fiscais brasileiros

- 📤 **Upload Múltiplos Formatos**:
  - XML (NFe, CTe, NFSe)
  - PDF (nativos e escaneados)
  - Imagens (JPG, PNG)

- 🔍 **Extração Inteligente**:
  - Dados do emitente e destinatário
  - Itens com descrição, quantidade e valores
  - Totais e impostos (ICMS, IPI, PIS, COFINS)
  - Informações fiscais completas

- ✅ **Validação Automática**:
  - CNPJ (algoritmo oficial)
  - CPF
  - Chave de acesso NFe (44 dígitos + dígito verificador)
  - Consistência de valores

- 💾 **Exportação**:
  - JSON completo
  - CSV de itens

- 📊 **Interface Visual**:
  - Dashboard de agentes em tempo real
  - Tabelas interativas
  - Histórico com busca e filtros

## 🚀 Como Usar

### 1. Acesse a aplicação
A aplicação está rodando em: **http://localhost:5000**

### 2. Faça upload de uma nota fiscal
- Arraste e solte ou clique para selecionar
- Formatos aceitos: XML, PDF, JPG, PNG

### 3. Processe o documento
- Clique em "🚀 Processar"
- Acompanhe o status de cada agente
- Visualize os dados extraídos

### 4. Exporte os resultados
- JSON: dados completos estruturados
- CSV: lista de itens para análise

## 🔧 Tecnologias

- **Streamlit**: Interface web interativa
- **LangGraph**: Orquestração de agentes
- **Groq API**: IA com modelos Llama 4 Scout
- **pypdfium2**: OCR sem dependência de Poppler
- **pdfplumber**: Extração de texto de PDFs
- **pytesseract**: OCR para imagens
- **pycpfcnpj**: Validação de documentos brasileiros

## 📖 Documentação Completa

Consulte `replit.md` para documentação técnica detalhada incluindo:
- Arquitetura do sistema
- Estrutura de agentes
- Workflow LangGraph
- Como adicionar novos agentes
- Exemplos de uso programático

## ⚙️ Configuração

O sistema requer a variável de ambiente `GROQ_API_KEY`:

1. Obtenha uma chave gratuita em: https://console.groq.com
