nome = input("digite seu nome")
numero_whatsapp = input("digite seu numero do whatsapp")
altura = float(input("digite sua altura"))
peso = float(input("digite seu peso"))

# Processamento
agua = peso * 35
agua_litros = agua / 1000


#Saída do programa
print(nome)
print(f"numero do whatsapp:{numero_whatsapp}")
print (f"altura:{altura} m")
print(f"peso:{peso} kg")
print(f"quantidade ideal de agua por dia: {agua:.0f} ml ({agua_litros:.2f} litros )")
