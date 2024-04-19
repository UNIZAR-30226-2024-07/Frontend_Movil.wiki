La documentación de Socket.io es bastante buena. Esto es un resumen de lo que se utiliza en el servidor. La información se extrajo de https://socket.io/

Aquí se encuentra concretamente cómo se usa en **Dart**: https://github.com/rikulo/socket.io-client-dart

---
# Esquema de envío y recibo de eventos
## **Partida pública**
### Solicitud
```js
typeID = ... // ID del tipo de partida pública
userID = ... // ID del usuario que solicita jugar
socket.emit("enter public board", { body: { typeId: typeID, 
                                            userId: userID }})
```

### Recibo de respuesta
```js
socket.on("starting public board", (boardId) => {
    ...
})
```

---
## **Partida de torneo**
### Solicitud
```js
tournamentID = ... // ID del torneo que se quiere jugar
round = ... // Ronda en la que se va a jugar el torneo: 8, 4, 2 ó 1
userID = ... // ID del usuario que solicita jugar
socket.emit("enter tournament board", { body: { tournamentId: tournamentID, 
                                                userId: userID }})
```

### Recibo de respuesta
```js
socket.on("starting tournament board", (boardId) => {
    ...
})
```

---
## **Partida privada**
### Solicitud de creación de partida
```js
name = ... // Nombre de la partida privada
password = ... // Contraseña de la partida
bankLevel = ... // Nombre del nivel de la banca: 'beginner', 'medium' ó 'expert'
numPlayers = ... // Un número del 2 al 4
bet = ... // Apuesta fija de la partida en cada ronda
userID = ... // ID del usuario que solicita crear la partida
socket.emit("create private board", { body: { name: name, 
                                              password: password,
                                              bankLevel: bankLevel,
                                              numPlayers: numPlayers,
                                              bet: bet,
                                              userId: userId }})
```

### Solicitud de entrada a una partida
```js
name = ... // Nombre de la partida privada
password = ... // Contraseña de la partida
userID = ... // ID del usuario que solicita entrar a una partida
socket.emit("enter private board", { body: { name: name, 
                                             password: password,
                                             userId: userId }})
```

### Recibo de respuesta
```js
socket.on("starting private board", (boardId) => {
    ...
})
```

---
# Funcionamiento Chat
## Envío de mensaje
```jsx
const sendMessage = async (event) => {
    socket.emit("new private message", { body: { boardId: boardId,
                                                 userId: user._id,
                                                 message: newMessage }})
    setNewMessage("")
}
```

## Recibo de mensajes
```jsx
useEffect(() => {
    socket.on("new message", (args) => {
        const message = args.message
        const name = args.name
        const userId = args.userId
    
        setMessages(prevMessages => [
            ...prevMessages,
            { message, name, userId }
        ])
    })
}, [])
```

```jsx
<div>
   {/* Renderizar cada mensaje */}
   {messages.map((message, index) => (
      <div className="message" key={index}>
         <p className="emitter">{message.userId === user._id ? 'Yo' : message.name }</p>
         <p className="content">{message.message}</p>
      </div>
   ))}
</div>
                
<form>
   <input
      type="text"
      value={newMessage}
      onChange={(e) => setNewMessage(e.target.value)}
   />
   <button onClick={(e) => sendMessage(e)}> Enviar </button>
</form>
```

---
# Ejemplo