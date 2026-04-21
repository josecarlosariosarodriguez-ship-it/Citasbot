# Citasbot
CitasEncuentrosGranma.2026 por telegram 


import telebot
import json
import os
import random
import string
import time
from datetime import datetime

TOKEN ="8425812578:AAG8-JLnk9X2n-njNUZ_Rd7eZSJi2u6Sn2Y" 
ADMIN_ID = "6511844580"
NUMERO_TRANSFER = "Tarjeta: 9205 0699 9205 0459 (Transfermóvil/Enzona)"
USUARIO_ADMIN = "@JCAR2003"

PRECIO_BONO = 20
PRECIO_PREMIUM = 50
PRIMEROS_SOCIOS = 10
PRIMEROS_GRATIS = 50
COMISION_SOCIO = 5

bot = telebot.TeleBot(TOKEN)

# Archivos
USUARIOS_FILE = "usuarios.json"
LIKES_FILE = "likes.json"
AFILIADOS_FILE = "afiliados.json"

def cargar_json(archivo):
    if os.path.exists(archivo):
        with open(archivo, "r") as f:
            return json.load(f)
    return {}

def guardar_json(archivo, datos):
    with open(archivo, "w") as f:
        json.dump(datos, f)

usuarios = cargar_json(USUARIOS_FILE)
likes = cargar_json(LIKES_FILE)
afiliados = cargar_json(AFILIADOS_FILE)

def generar_codigo():
    return ''.join(random.choices(string.ascii_uppercase + string.digits, k=8))

# ==================== COMANDO START ====================

@bot.message_handler(commands=['start'])
def start(message):
    chat_id = str(message.chat.id)
    
    # Verificar si viene con referencia de afiliado
    if len(message.text.split()) > 1:
        ref = message.text.split()[1]
        if ref.startswith("ref_"):
            ref_id = ref.replace("ref_", "")
            if ref_id != chat_id and ref_id in usuarios:
                if chat_id not in usuarios:
                    usuarios[chat_id] = {}
                usuarios[chat_id]["invitado_por"] = ref_id
                guardar_json(USUARIOS_FILE, usuarios)
                bot.send_message(ref_id, f"🎉 ¡Nuevo usuario se registró con tu enlace!")
    
    # Contar estadísticas
    usuarios_totales = [u for u in usuarios.values() if u.get("completado", False)]
    cantidad = len(usuarios_totales)
    cupos_socios = PRIMEROS_SOCIOS - cantidad
    cupos_gratis = PRIMEROS_GRATIS - cantidad
    if cupos_socios < 0:
        cupos_socios = 0
    if cupos_gratis < 0:
        cupos_gratis = 0
    
    mensaje = (
        f"🔥 **CITAS GRANMA** 🔥\n\n"
        f"💬 Conoce personas en tu municipio.\n\n"
        f"📊 **ESTADO ACTUAL:**\n"
        f"👥 Usuarios registrados: {cantidad}\n"
        f"👑 Cupos de SOCIO restantes: {cupos_socios}\n"
        f"🎁 Cupos GRATIS restantes: {cupos_gratis}\n\n"
    )
    
    if cantidad < PRIMEROS_SOCIOS:
        mensaje += (
            f"👑 **¡PUEDES SER SOCIO FUNDADOR!** 👑\n\n"
            f"Los primeros {PRIMEROS_SOCIOS} en registrarse reciben:\n"
            f"✅ Bono GRATIS para siempre\n"
            f"💰 5 CUP por cada amigo que invite y pague\n"
            f"⭐ Categoría especial de SOCIO\n\n"
        )
    elif cantidad < PRIMEROS_GRATIS:
        mensaje += (
            f"🎁 **BONO GRATIS** 🎁\n\n"
            f"Los primeros {PRIMEROS_GRATIS} reciben bono gratis.\n"
            f"💰 Los socios ({PRIMEROS_SOCIOS}) además ganan comisiones.\n\n"
        )
    else:
        mensaje += (
            f"💰 **PROMOCIÓN FINALIZADA** 💰\n\n"
            f"Los primeros {PRIMEROS_GRATIS} ya pasaron.\n"
            f"Para activar el bono: /pagar_bono (20 CUP)\n\n"
        )
    
    mensaje += (
        f"📌 **COMANDOS:**\n"
        f"/registro - Crear tu perfil (GRATIS)\n"
        f"/buscar - Buscar personas cerca de ti\n"
        f"/afiliado - Ver tu enlace (solo socios ganan comisión)\n"
        f"/ayuda - Más información\n\n"
        f"💡 **¡Regístrate ahora!** /registro"
    )
    
    bot.send_message(message.chat.id, mensaje, parse_mode="Markdown")

# ==================== REGISTRO ====================

@bot.message_handler(commands=['registro'])
def registro(message):
    chat_id = str(message.chat.id)
    if chat_id in usuarios and usuarios[chat_id].get("completado", False):
        bot.send_message(message.chat.id, "✅ Ya estás registrado. Usa /buscar para conocer gente.")
        return
    
    if chat_id not in usuarios:
        usuarios[chat_id] = {}
    
    msg = bot.send_message(message.chat.id, "📝 ¿Cómo te llamas?")
    bot.register_next_step_handler(msg, guardar_nombre)

def guardar_nombre(message):
    nombre = message.text
    chat_id = str(message.chat.id)
    usuarios[chat_id]["nombre"] = nombre
    usuarios[chat_id]["paso"] = "edad"
    guardar_json(USUARIOS_FILE, usuarios)
    msg = bot.send_message(message.chat.id, "🎂 ¿Cuántos años tienes?")
    bot.register_next_step_handler(msg, lambda m: guardar_edad(m, nombre))

def guardar_edad(message, nombre):
    edad = message.text
    chat_id = str(message.chat.id)
    usuarios[chat_id]["edad"] = edad
    usuarios[chat_id]["paso"] = "municipio"
    guardar_json(USUARIOS_FILE, usuarios)
    msg = bot.send_message(message.chat.id, "📍 ¿De qué municipio de Granma eres?\nEjemplos: Bayamo, Manzanillo, Pilón, Yara, Guisa, Jiguaní, Río Cauto, Bartolomé Masó, Campechuela, Media Luna, Niquero")
    bot.register_next_step_handler(msg, lambda m: guardar_municipio(m, nombre, edad))

def guardar_municipio(message, nombre, edad):
    municipio = message.text
    chat_id = str(message.chat.id)
    usuarios[chat_id]["municipio"] = municipio
    usuarios[chat_id]["paso"] = "bio"
    guardar_json(USUARIOS_FILE, usuarios)
    msg = bot.send_message(message.chat.id, "✍️ Escribe una breve descripción tuya (qué buscas, gustos, etc.)")
    bot.register_next_step_handler(msg, lambda m: guardar_bio(m, nombre, edad, municipio))

def guardar_bio(message, nombre, edad, municipio):
    bio = message.text
    chat_id = str(message.chat.id)
    usuarios[chat_id]["bio"] = bio
    usuarios[chat_id]["paso"] = "foto"
    guardar_json(USUARIOS_FILE, usuarios)
    msg = bot.send_message(message.chat.id, "📸 **ENVÍA UNA FOTO TUYA** (obligatorio)\n\nEnvía una foto clara de tu rostro.")
    bot.register_next_step_handler(msg, lambda m: guardar_foto(m, nombre, edad, municipio, bio))

def guardar_foto(message, nombre, edad, municipio, bio):
    chat_id = str(message.chat.id)
    
    if message.photo:
        foto_id = message.photo[-1].file_id
        usuarios[chat_id]["foto"] = foto_id
        usuarios[chat_id]["paso"] = "telefono"
        guardar_json(USUARIOS_FILE, usuarios)
        msg = bot.send_message(message.chat.id, "📞 **ENVÍA TU NÚMERO DE TELÉFONO** (obligatorio)\n\nEjemplo: +53 5XXX XX XX\n\n⚠️ Tu número quedará OCULTO hasta que actives el bono.")
        bot.register_next_step_handler(msg, lambda m: guardar_telefono(m, nombre, edad, municipio, bio, foto_id))
    else:
        bot.send_message(message.chat.id, "❌ Debes enviar una FOTO. Usa /registro de nuevo.")

def guardar_telefono(message, nombre, edad, municipio, bio, foto_id):
    chat_id = str(message.chat.id)
    telefono = message.text
    
    # Contar cuántos usuarios ya están registrados
    usuarios_reales = [u for u in usuarios.values() if u.get("completado", False)]
    cantidad_actual = len(usuarios_reales)
    numero_orden = cantidad_actual + 1
    
    # Determinar tipo de usuario
    if numero_orden <= PRIMEROS_SOCIOS:
        bono_activo = True
        tipo_usuario = "socio"
        comision = COMISION_SOCIO
        mensaje_bono = (
            f"👑 **¡FELICIDADES! ERES SOCIO FUNDADOR** 👑\n\n"
            f"✅ Eres el usuario N° {numero_orden} de los primeros {PRIMEROS_SOCIOS}.\n"
            f"💰 Bono GRATIS para siempre.\n"
            f"💸 Ganas 5 CUP por cada amigo que se registre con tu enlace y pague.\n\n"
            f"📲 Comparte tu enlace: /afiliado\n"
            f"📞 Usa /contactar cuando tengas matches."
        )
    elif numero_orden <= PRIMEROS_GRATIS:
        bono_activo = True
        tipo_usuario = "gratis_normal"
        comision = 0
        mensaje_bono = (
            f"🎁 **BONO GRATIS** 🎁\n\n"
            f"✅ Eres el usuario N° {numero_orden} de los primeros {PRIMEROS_GRATIS}.\n"
            f"💰 Bono GRATIS para siempre.\n\n"
            f"📞 Usa /contactar cuando tengas matches.\n"
            f"💡 Los primeros {PRIMEROS_SOCIOS} socios ganan comisiones por invitar."
        )
    else:
        bono_activo = False
        tipo_usuario = "normal"
        comision = 0
        mensaje_bono = (
            f"🔒 **Bono inactivo** 🔒\n\n"
            f"📊 Eres el usuario N° {numero_orden}.\n"
            f"💰 Los primeros {PRIMEROS_GRATIS} fueron gratis.\n"
            f"📲 Para activar tu bono: /pagar_bono (20 CUP)\n"
            f"💳 Tarjeta: {NUMERO_TRANSFER}"
        )
    
    usuarios[chat_id] = {
        "nombre": nombre,
        "edad": edad,
        "municipio": municipio,
        "bio": bio,
        "foto": foto_id,
        "telefono": telefono,
        "bono_activo": bono_activo,
        "numero_orden": numero_orden,
        "tipo_usuario": tipo_usuario,
        "comision": comision,
        "premium": False,
        "matches": [],
        "mis_likes": [],
        "completado": True,
        "fecha_registro": datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    }
    guardar_json(USUARIOS_FILE, usuarios)
    
    # Registrar como afiliado si es socio
    if tipo_usuario == "socio" and chat_id not in afiliados:
        afiliados[chat_id] = {
            "nombre": nombre,
            "tipo": "socio",
            "comision": comision,
            "invitados": [],
            "ganancias": 0,
            "pagado": 0
        }
        guardar_json(AFILIADOS_FILE, afiliados)
    
    # Avisar al admin
    restantes_socios = PRIMEROS_SOCIOS - numero_orden
    restantes_gratis = PRIMEROS_GRATIS - numero_orden
    if restantes_socios >= 0:
        bot.send_message(ADMIN_ID, 
            f"📊 **NUEVO REGISTRO**\n"
            f"👤 {nombre}\n"
            f"🔢 N° {numero_orden}\n"
            f"👑 Tipo: {tipo_usuario.upper()}\n"
            f"🎁 Cupos socio restantes: {restantes_socios}\n"
            f"🎁 Cupos gratis restantes: {restantes_gratis}")
    
    bot.send_message(message.chat.id,
        f"✅ **REGISTRO COMPLETADO** ✅\n\n"
        f"👤 {nombre}, {edad} años\n"
        f"📍 {municipio}\n"
        f"📸 Foto: ✅\n"
        f"📞 Teléfono: ✅ guardado\n"
        f"🔢 N° de usuario: {numero_orden}\n"
        f"👑 Tipo: {tipo_usuario.upper()}\n\n"
        f"{mensaje_bono}\n\n"
        f"🔍 Para ver perfiles: /buscar\n"
        f"❤️ Para dar like: /like ID\n"
        f"📞 Para ver números: /contactar (si tienes bono activo)\n\n"
        f"🤝 Gana dinero invitando amigos: /afiliado",
        parse_mode="Markdown")

# ==================== AFILIADOS ====================

@bot.message_handler(commands=['afiliado'])
def afiliado(message):
    chat_id = str(message.chat.id)
    
    if chat_id not in usuarios or not usuarios[chat_id].get("completado", False):
        bot.send_message(message.chat.id, "Primero usa /registro para crear tu perfil.")
        return
    
    tipo = usuarios[chat_id].get("tipo_usuario", "normal")
    
    if tipo == "normal":
        bot.send_message(message.chat.id,
            f"🤝 **PROGRAMA DE AFILIADOS** 🤝\n\n"
            f"💰 Por cada amigo que se registre con tu enlace y pague, ganas 5 CUP.\n\n"
            f"📲 **Para ser afiliado, necesitas activar el bono primero.**\n"
            f"/pagar_bono (20 CUP)\n\n"
            f"💡 Los primeros {PRIMEROS_SOCIOS} socios ya tienen esta función activa.",
            parse_mode="Markdown")
        return
    
    if chat_id not in afiliados:
        afiliados[chat_id] = {
            "nombre": usuarios[chat_id]["nombre"],
            "tipo": tipo,
            "comision": usuarios[chat_id].get("comision", COMISION_SOCIO),
            "invitados": [],
            "ganancias": 0,
            "pagado": 0
        }
        guardar_json(AFILIADOS_FILE, afiliados)
    
    enlace = f"https://t.me/{bot.get_me().username}?start=ref_{chat_id}"
    por_cobrar = afiliados[chat_id]["ganancias"] - afiliados[chat_id]["pagado"]
    comision = afiliados[chat_id]["comision"]
    
    bot.send_message(message.chat.id,
        f"🤝 **PROGRAMA DE AFILIADOS** 🤝\n\n"
        f"👑 **Tipo:** {tipo.upper()}\n"
        f"💰 **Tu comisión:** {comision} CUP por cada amigo que pague\n\n"
        f"🔗 **TU ENLACE PERSONAL:**\n"
        f"`{enlace}`\n\n"
        f"📊 **TUS ESTADÍSTICAS:**\n"
        f"• 👥 Invitados: {len(afiliados[chat_id]['invitados'])}\n"
        f"• 💰 Ganancias totales: {afiliados[chat_id]['ganancias']} CUP\n"
        f"• 💸 Pagado: {afiliados[chat_id]['pagado']} CUP\n"
        f"• 📦 Por cobrar: {por_cobrar} CUP\n\n"
        f"💡 **¿Cómo ganar?**\n"
        f"Comparte tu enlace. Cuando alguien se registre y pague el bono, ganas {comision} CUP.\n\n"
        f"💰 Para cobrar: /cobrar",
        parse_mode="Markdown")

@bot.message_handler(commands=['cobrar'])
def cobrar(message):
    chat_id = str(message.chat.id)
    
    if chat_id not in afiliados:
        bot.send_message(message.chat.id, "Primero usa /afiliado para activar tu enlace.")
        return
    
    por_cobrar = afiliados[chat_id]["ganancias"] - afiliados[chat_id]["pagado"]
    if por_cobrar <= 0:
        bot.send_message(message.chat.id, "No tienes dinero por cobrar. Invita más amigos.")
        return
    
    codigo = generar_codigo()
    
    bot.send_message(message.chat.id,
        f"💰 **SOLICITUD DE COBRO** 💰\n\n"
        f"💰 Monto a cobrar: {por_cobrar} CUP\n\n"
        f"🔑 **TU CÓDIGO DE COBRO:** `{codigo}`\n\n"
        f"📲 **PASOS:**\n"
        f"1. Envía este código al admin: {USUARIO_ADMIN}\n"
        f"2. Envía tu número de Transfermóvil\n"
        f"3. Espera que el admin te pague\n\n"
        f"⚠️ No pierdas este código.",
        parse_mode="Markdown")
    
    bot.send_message(ADMIN_ID, 
        f"💰 **SOLICITUD DE COBRO**\n"
        f"👤 Afiliado: {afiliados[chat_id]['nombre']}\n"
        f"👑 Tipo: {afiliados[chat_id]['tipo']}\n"
        f"💰 Monto: {por_cobrar} CUP\n"
        f"🔑 Código: `{codigo}`",
        parse_mode="Markdown")

# ==================== PAGOS Y ACTIVACIÓN ====================

@bot.message_handler(commands=['pagar_bono'])
def pagar_bono(message):
    chat_id = str(message.chat.id)
    
    if chat_id not in usuarios:
        bot.send_message(message.chat.id, "Primero usa /registro")
        return
    
    if usuarios[chat_id].get("bono_activo", False):
        bot.send_message(message.chat.id, "✅ Ya tienes el bono activo. Usa /contactar")
        return
    
    codigo = generar_codigo()
    
    bot.send_message(message.chat.id,
        f"💰 **BONO DE CONTACTO: 20 CUP** 💰\n\n"
        f"🔑 **CÓDIGO DE PAGO:** `{codigo}`\n\n"
        f"📲 **PASOS PARA PAGAR:**\n"
        f"1. Abre Transfermóvil o Enzona\n"
        f"2. Transfiere **20 CUP** a la siguiente cuenta:\n"
        f"   `{NUMERO_TRANSFER}`\n"
        f"3. En el mensaje de la transferencia, **ESCRIBE ESTE CÓDIGO:** `{codigo}`\n"
        f"4. Espera a que el admin active tu bono\n\n"
        f"✅ Te avisaremos cuando esté activado.",
        parse_mode="Markdown")
    
    bot.send_message(ADMIN_ID, 
        f"💰 **SOLICITUD DE BONO**\n"
        f"👤 Usuario: {usuarios[chat_id]['nombre']}\n"
        f"🆔 ID: `{chat_id}`\n"
        f"🔑 Código: `{codigo}`\n\n"
        f"📲 Activar: `/activar {chat_id}`",
        parse_mode="Markdown")

@bot.message_handler(commands=['activar'])
def activar_bono(message):
    if str(message.chat.id) != ADMIN_ID:
        bot.send_message(message.chat.id, "❌ No autorizado")
        return
    
    try:
        usuario_id = message.text.split()[1]
    except:
        bot.send_message(message.chat.id, "Uso: /activar ID_usuario")
        return
    
    if usuario_id not in usuarios:
        bot.send_message(message.chat.id, "Usuario no encontrado")
        return
    
    if usuarios[usuario_id].get("bono_activo", False):
        bot.send_message(message.chat.id, f"⚠️ {usuarios[usuario_id]['nombre']} ya tiene bono activo")
        return
    
    # Activar bono
    usuarios[usuario_id]["bono_activo"] = True
    guardar_json(USUARIOS_FILE, usuarios)
    
    # Dar comisión al socio que invitó
    invitado_por = usuarios[usuario_id].get("invitado_por")
    comision = 0
    if invitado_por and invitado_por in afiliados:
        comision = afiliados[invitado_por].get("comision", 0)
        if comision > 0:
            afiliados[invitado_por]["ganancias"] += comision
            if usuario_id not in afiliados[invitado_por]["invitados"]:
                afiliados[invitado_por]["invitados"].append(usuario_id)
            guardar_json(AFILIADOS_FILE, afiliados)
            bot.send_message(invitado_por, 
                f"💰 **¡Ganaste {comision} CUP!**\n\n"
                f"👤 {usuarios[usuario_id]['nombre']} pagó el bono usando tu enlace.\n"
                f"📊 Tus ganancias: {afiliados[invitado_por]['ganancias']} CUP\n\n"
                f"📲 Para cobrar: /cobrar",
                parse_mode="Markdown")
    
    # Avisar al usuario
    bot.send_message(usuario_id,
        f"✅ **¡BONO ACTIVADO!** ✅\n\n"
        f"📞 Usa /contactar para ver los números de tus matches.\n\n"
        f"💬 ¡Escríbeles por WhatsApp!",
        parse_mode="Markdown")
    
    # Avisar al admin
    bot.send_message(ADMIN_ID,
        f"✅ **BONO ACTIVADO**\n"
        f"👤 Usuario: {usuarios[usuario_id]['nombre']}\n"
        f"💰 Tú ganas: 15 CUP\n"
        f"🤝 Socio ganó: {comision} CUP",
        parse_mode="Markdown")
    
    # Enviar números si tiene matches
    mis_matches = usuarios[usuario_id].get("matches", [])
    if mis_matches:
        texto = "📞 **TUS MATCHS** 📞\n\n"
        for match_id in mis_matches:
            numero = usuarios[match_id].get("telefono", "No disponible")
            texto += f"👤 {usuarios[match_id]['nombre']}: `{numero}`\n"
        texto += f"\n📲 **Tu número:** `{usuarios[usuario_id]['telefono']}`"
        bot.send_message(usuario_id, texto, parse_mode="Markdown")
        
        mi_numero = usuarios[usuario_id].get("telefono", "No disponible")
        for match_id in mis_matches:
            bot.send_message(match_id, 
                f"📞 {usuarios[usuario_id]['nombre']} ha activado el contacto.\n\n"
                f"**Su número:** `{mi_numero}`",
                parse_mode="Markdown")

# ==================== BUSCAR Y LIKES ====================

@bot.message_handler(commands=['buscar'])
def buscar(message):
    chat_id = str(message.chat.id)
    
    if chat_id not in usuarios or not usuarios[chat_id].get("completado", False):
        bot.send_message(message.chat.id, "Primero usa /registro")
        return
    
    usuarios_reales = [uid for uid in usuarios.keys() 
                      if uid != chat_id 
                      and usuarios[uid].get("municipio") == usuarios[chat_id].get("municipio")
                      and usuarios[uid].get("completado", False)]
    
    if not usuarios_reales:
        bot.send_message(message.chat.id, 
            f"😢 No hay usuarios en {usuarios[chat_id].get('municipio')} aún.\n\n"
            f"💡 **Invita amigos:**\n"
            f"/afiliado - Obtén tu enlace\n\n"
            f"💰 Los primeros {PRIMEROS_SOCIOS} socios ganan 5 CUP por cada invitado que pague.",
            parse_mode="Markdown")
        return
    
    if "indice_busqueda" not in usuarios[chat_id]:
        usuarios[chat_id]["indice_busqueda"] = 0
    
    indice = usuarios[chat_id]["indice_busqueda"]
    if indice >= len(usuarios_reales):
        indice = 0
        usuarios[chat_id]["indice_busqueda"] = 0
    
    otro = usuarios_reales[indice]
    usuarios[chat_id]["ultimo_visto"] = otro
    usuarios[chat_id]["indice_busqueda"] = indice + 1
    guardar_json(USUARIOS_FILE, usuarios)
    
    u = usuarios[otro]
    insignia = " 👑 SOCIO" if u.get("tipo_usuario") == "socio" else ""
    
    if "foto" in u:
        bot.send_photo(chat_id, u["foto"],
            caption=f"👤 **{u['nombre']}**{insignia}\n"
            f"🎂 {u['edad']} años\n"
            f"📍 {u['municipio']}\n"
            f"📝 {u['bio']}\n\n"
            f"✅ **¿Te gusta?** Escribe: `/like {otro}`\n"
            f"❌ **Siguiente:** /buscar",
            parse_mode="Markdown")

@bot.message_handler(commands=['like'])
