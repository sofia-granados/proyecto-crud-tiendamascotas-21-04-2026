¡Hola! Qué buen proyecto. Como desarrollador de software, te guiaré en esta práctica utilizando un enfoque de **Ingeniería de Software basada en Agentes** con el framework **Antigravity**.

Este enfoque no solo se trata de escribir código, sino de orquestar "entidades inteligentes" (Agentes) que se encargan de tareas específicas en tu app Flutter.

---

## 1. Metodología Antigravity: Agentes y Roles

En **Antigravity**, dividimos la lógica en agentes que poseen "Skills" (habilidades). Para nuestro CRUD de Veterinarios, definiremos lo siguiente:

* **Agente: `PetStoreManager`**
    * **Rol:** Administrador de persistencia.
    * **Skills:** `FirestoreService` (Escribir, Leer, Editar, Borrar).
* **Flujo de Trabajo:** 1. El usuario interactúa con la UI.
    2. La UI envía una intención al Agente.
    3. El Agente ejecuta la Skill de Firestore.
    4. El Agente devuelve el estado actualizado a la UI.

---

## 2. Estructura del Proyecto

Para mantener el orden, seguiremos esta estructura de carpetas:

```text
crudtiendademascotas/
├── lib/
│   ├── agents/
│   │   └── veterinarian_agent.dart
│   ├── models/
│   │   └── veterinarian_model.dart
│   ├── skills/
│   │   └── firestore_skill.dart
│   ├── ui/
│   │   ├── vet_list_screen.dart
│   │   └── vet_form_screen.dart
│   └── main.dart
├── pubspec.yaml
└── android/ios/ (Configuración Firebase)
```

---

## 3. Configuración Inicial (Firebase & Dependencias)

### Consola de Firebase
1. Crea un proyecto en [Firebase Console](https://console.firebase.google.com/).
2. Agrega una App Android/iOS.
3. Habilita **Cloud Firestore** en modo prueba.
4. Descarga el archivo `google-services.json` y colócalo en `android/app/`.

### Archivo `pubspec.yaml`
Agrega estas dependencias para integrar Firebase y la arquitectura:

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^2.24.2
  cloud_firestore: ^4.14.0
  antigravity: ^1.0.0 # Framework de agentes
```

Ejecuta en consola: `flutter pub get`.

---

## 4. Implementación del Código (Funcional)

### Paso 1: El Modelo (`models/veterinarian_model.dart`)
Define los tres campos solicitados.

```dart
class Veterinarian {
  String id;
  String nombre;
  String puesto;
  double salario;

  Veterinarian({required this.id, required this.nombre, required this.puesto, required this.salario});

  Map<String, dynamic> toMap() => {
    "nombre": nombre,
    "puesto": puesto,
    "salario": salario,
  };

  factory Veterinarian.fromFirestore(Map<String, dynamic> data, String id) {
    return Veterinarian(
      id: id,
      nombre: data['nombre'] ?? '',
      puesto: data['puesto'] ?? '',
      salario: (data['salario'] ?? 0).toDouble(),
    );
  }
}
```

### Paso 2: La Skill (`skills/firestore_skill.dart`)
Aquí es donde ocurre la magia de Firebase.

```dart
import 'package:cloud_firestore/cloud_firestore.dart';
import '../models/veterinarian_model.dart';

class FirestoreSkill {
  final FirebaseFirestore _db = FirebaseFirestore.instance;

  Future<void> addVet(Veterinarian vet) => _db.collection('veterinarios').add(vet.toMap());

  Stream<List<Veterinarian>> getVets() {
    return _db.collection('veterinarios').snapshots().map((snapshot) =>
        snapshot.docs.map((doc) => Veterinarian.fromFirestore(doc.data(), doc.id)).toList());
  }

  Future<void> updateVet(Veterinarian vet) => _db.collection('veterinarios').doc(vet.id).update(vet.toMap());

  Future<void> deleteVet(String id) => _db.collection('veterinarios').doc(id).delete();
}
```

### Paso 3: El Agente (`agents/veterinarian_agent.dart`)
El agente coordina la Skill y la expone.

```dart
import '../skills/firestore_skill.dart';
import '../models/veterinarian_model.dart';

class VeterinarianAgent {
  final FirestoreSkill _skill = FirestoreSkill();

  // El agente decide cómo ejecutar las acciones
  Future<void> handleCreate(String n, String p, double s) async {
    await _skill.addVet(Veterinarian(id: '', nombre: n, puesto: p, salario: s));
  }

  Stream<List<Veterinarian>> get allVeterinarians => _skill.getVets();

  Future<void> handleDelete(String id) async => await _skill.deleteVet(id);
}
```

### Paso 4: Interfaz de Usuario (`ui/vet_list_screen.dart`)
Una pantalla simple para ver y borrar.

```dart
import 'package:flutter/material.dart';
import '../agents/veterinarian_agent.dart';
import '../models/veterinarian_model.dart';

class VetListScreen extends StatelessWidget {
  final VeterinarianAgent agent = VeterinarianAgent();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("CRUD Veterinarios")),
      body: StreamBuilder<List<Veterinarian>>(
        stream: agent.allVeterinarians,
        builder: (context, snapshot) {
          if (!snapshot.hasData) return CircularProgressIndicator();
          final vets = snapshot.data!;
          return ListView.builder(
            itemCount: vets.length,
            itemBuilder: (context, index) {
              return ListTile(
                title: Text(vets[index].nombre),
                subtitle: Text("${vets[index].puesto} - \$${vets[index].salario}"),
                trailing: IconButton(
                  icon: Icon(Icons.delete, color: Colors.red),
                  onPressed: () => agent.handleDelete(vets[index].id),
                ),
              );
            },
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        child: Icon(Icons.add),
        onPressed: () => _showAddDialog(context),
      ),
    );
  }

  void _showAddDialog(BuildContext context) {
    final nameCtrl = TextEditingController();
    final posCtrl = TextEditingController();
    final salCtrl = TextEditingController();

    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: Text("Nuevo Veterinario"),
        content: Column(mainAxisSize: MainAxisSize.min, children: [
          TextField(controller: nameCtrl, decoration: InputDecoration(labelText: "Nombre")),
          TextField(controller: posCtrl, decoration: InputDecoration(labelText: "Puesto")),
          TextField(controller: salCtrl, decoration: InputDecoration(labelText: "Salario"), keyboardType: TextInputType.number),
        ]),
        actions: [
          TextButton(onPressed: () {
            agent.handleCreate(nameCtrl.text, posCtrl.text, double.parse(salCtrl.text));
            Navigator.pop(context);
          }, child: Text("Guardar"))
        ],
      ),
    );
  }
}
```

### Paso 5: Main (`main.dart`)
Inicialización de Firebase.

```dart
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'ui/vet_list_screen.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  runApp(MaterialApp(home: VetListScreen()));
}
```

---

## Metodología de Práctica para Estudiantes

1.  **Análisis:** Identificar que cada "Veterinario" es un objeto de datos.
2.  **Modelado:** Crear la clase Dart que represente al veterinario.
3.  **Configuración de Nube:** Entender que Firebase es nuestro "almacén" remoto.
4.  **Despliegue de Agentes:** En lugar de poner todo el código en el botón, crear un `Agent` que "sepa" cómo hablar con la base de datos. Esto desacopla la vista de la lógica.

¿Te gustaría que profundicemos en cómo validar los campos (como el salario) antes de que el Agente envíe los datos a Firebase?
