Codigo para composiçao RGB

---- copie a partir daqui: 
import arcpy
import os

# Define o ambiente de trabalho
arcpy.env.workspace = r"C:\caminho\para\suas\bandas"  # <-- Altere aqui
arcpy.env.overwriteOutput = True

# Define os caminhos das bandas 4 (R), 3 (G), 2 (B)
banda4 = r"C:\caminho\para\suas\bandas\LC08_L1TP_XXXX_B4.TIF"  # Vermelho
banda3 = r"C:\caminho\para\suas\bandas\LC08_L1TP_XXXX_B3.TIF"  # Verde
banda2 = r"C:\caminho\para\suas\bandas\LC08_L1TP_XXXX_B2.TIF"  # Azul

# Caminho de saída
saida_rgb = os.path.join(arcpy.env.workspace, "landsat8_RGB.tif")

# Cria a composição RGB
arcpy.management.CompositeBands([banda4, banda3, banda2], saida_rgb)

print(f"✅ Composição RGB criada com sucesso em:\n{saida_rgb}")
