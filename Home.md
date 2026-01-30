# **no-show-training-api**


## 🛡️ Validation ✅
### POST /validate  (Recebe arquivo -> Verifica colunas, tipos e extensão, retornando se está correto ou incorreto)

## 🎓 Training Pipeline ⏳
### POST /upload-and-train (Recebe conteúdo de arquivo .csv, .xlsx ou .parquet -> Retorna quando foi feito, tempo de treinamento, métricas)
* Receber um arquivo e retreinar o modelo
1. Upload do arquivo ✅
2. Download do config.yaml (Blob storage) ⏳
3. Passar config.yaml para o no-show-lib ⏳ (ajustar no no-show-lib)
4. Pré-processamento e Engenharia de Features ⏳ (ajustar no no-show-lib)
5. [Analisar como salvamos os dados após a engenharia de features] 
6. Treinamento do Modelo ⏳ (ajustar no no-show-lib)
7. Avaliação (Se acurácia < X%, aborta) ⏳
8. Upload para Azure Blob Storage (v1, v2...) ✅
9. Registrar o novo modelo na tabela de modelos ⏳
10. Merge com dados novos do Banco de Logs (Opcional - deixar para depois) ⏳ 

## ⚙️ System ⏳
### GET /health   
* Retorna o status do sistema atualmente

## 🗄️ Model Management ⏳
### GET /models (Lista todas as versões treinadas e suas métricas)
