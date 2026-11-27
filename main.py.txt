import os

RUTA_ARCHIVO = os.path.join("datos", "expedientes.txt")
PREFIJO_CODIGO = "CHO-2026-"
CAMPOS = ["codigo", "dni", "correo", "celular"]


# --- Utilidades ---
def numero_codigo(codigo):
    """Devuelve el número final de un código (CHO-2026-005 -> 5). Si falla, 0."""
    try:
        return int(codigo.split("-")[-1])
    except ValueError:
        return 0


def validar_dni(dni):
    return len(dni) == 8 and dni.isdigit()


def validar_correo(correo):
    return "|" not in correo and "@" in correo and "." in correo.split("@")[-1]


def validar_celular(celular):
    # Celular peruano: 9 dígitos y empieza con 9
    return len(celular) == 9 and celular.isdigit() and celular.startswith("9")


def siguiente_codigo(expedientes):
    mayor = max((numero_codigo(exp["codigo"]) for exp in expedientes), default=0)
    return f"{PREFIJO_CODIGO}{mayor + 1:03d}"


# --- Persistencia ---
def cargar_datos():
    if not os.path.exists(RUTA_ARCHIVO):
        return []
    with open(RUTA_ARCHIVO, "r", encoding="utf-8") as f:
        datos = [
            dict(zip(CAMPOS, partes))
            for linea in f
            if len(partes := linea.strip().split("|")) >= 4
        ]
    # La búsqueda binaria necesita la lista ordenada
    return sorted(datos, key=lambda exp: numero_codigo(exp["codigo"]))


def guardar_en_disco(exp):
    os.makedirs(os.path.dirname(RUTA_ARCHIVO), exist_ok=True)
    with open(RUTA_ARCHIVO, "a", encoding="utf-8") as f:
        f.write(f"{exp['codigo']}|{exp['dni']}|{exp['correo']}|{exp['celular']}\n")


# --- Búsqueda ---
def busqueda_binaria(ordenados, codigo_buscado):
    codigo = codigo_buscado.strip().upper()
    if not codigo.startswith(PREFIJO_CODIGO):
        return None
    try:
        objetivo = int(codigo.split("-")[-1])
    except ValueError:
        return None

    inicio, fin = 0, len(ordenados) - 1
    while inicio <= fin:
        medio = (inicio + fin) // 2
        valor = numero_codigo(ordenados[medio]["codigo"])

        if valor < objetivo:
            inicio = medio + 1
        elif valor > objetivo:
            fin = medio - 1
        else:
            return ordenados[medio]
    return None


# --- Acciones ---
def mostrar_expediente(exp):
    print("-" * 40)
    for k in CAMPOS:
        print(f"{k.capitalize()} : {exp[k]}")


def registrar(expedientes):
    # Reingresar hasta que el DNI sea válido (como en el diagrama)
    while True:
        dni = input("Ingrese DNI: ").strip()
        if validar_dni(dni):
            break
        print("Error: DNI inválido.")

    if any(exp["dni"] == dni for exp in expedientes):
        print("Error: ya existe un expediente con ese DNI.")
        return

    correo = input("Ingrese correo: ").strip()
    if not validar_correo(correo):
        print("Error: correo inválido.")
        return

    celular = input("Ingrese celular: ").strip()
    if not validar_celular(celular):
        print("Error: el celular debe tener 9 dígitos y empezar con 9.")
        return

    nuevo = {
        "codigo": siguiente_codigo(expedientes),
        "dni": dni,
        "correo": correo,
        "celular": celular,
    }
    expedientes.append(nuevo)
    guardar_en_disco(nuevo)
    print(f"Expediente registrado con código: {nuevo['codigo']}")

def buscar(expedientes):
    codigo = input("Ingrese el código del expediente: ").strip()
    ordenados = sorted(expedientes, key=lambda exp: numero_codigo(exp["codigo"]))
    resultado = busqueda_binaria(ordenados, codigo)

    if resultado:
        mostrar_expediente(resultado)
        print("-" * 40)
    else:
        print("Error: expediente no hallado.")


def listar(expedientes):
    if not expedientes:
        print("No hay expedientes registrados.")
        return
    for exp in expedientes:
        mostrar_expediente(exp)
    print("-" * 40)
    print(f"Total de expedientes: {len(expedientes)}")

def main():
    expedientes = cargar_datos()
    acciones = {"1": registrar, "2": buscar, "3": listar}

    while True:
        print("\n========== MENÚ PRINCIPAL ==========")
        print("(1) Registrar\n(2) Buscar\n(3) Listar\n(4) Salir")

        opcion = input("Ingrese una opción: ").strip()

        if opcion == "4":
            print("Saliendo del sistema...")
            break                     
        elif opcion in acciones:
            acciones[opcion](expedientes)
        else:
            print("Opción no válida.")

        # Después de cualquier acción (1, 2, 3 o inválida)
        continuar = input("¿Desea continuar? (SI/NO): ").strip().upper()
        if continuar != "SI":
            break   
        
                           
if __name__ == "__main__":
    main()        
