# **no-show-training-api**


## 🛡️ Validation ✅
### POST /validate  (Recebe arquivo -> Verifica colunas, tipos e extensão, retornando se está correto ou incorreto)

## 🎓 Training Pipeline ⏳
### POST /upload-and-train (Recebe conteúdo de arquivo .csv, .xlsx ou .parquet -> Retorna quando foi feito, tempo de treinamento, métricas)
* Receber um arquivo e retreinar o modelo
1. Upload do arquivo ✅
2. Download do config.yaml (Blob storage) ✅
3. Passar config.yaml para o no-show-lib ✅ (ajustar no no-show-lib)
4. Salvar em 1 tabela de pré-processamento dos dados ✅
5. Pré-processamento e Engenharia de Features ✅ (ajustar no no-show-lib)
6. Salvamento pós engenharia de features ✅
7. Treinamento do Modelo ✅ (ajustar no no-show-lib)
8. Avaliação (Se acurácia < X%, aborta) ⏳
9. Upload para Azure Blob Storage (v1, v2...) ✅
10. Registrar o novo modelo na tabela de modelos ✅

## ⚙️ System ✅
### GET /health   
* Retorna o status do sistema atualmente

## 🗄️ Model Management ✅
### GET /model-history (Lista todas as versões treinadas e suas métricas)
