// ══════════════════════════════════════════════
// 1. CONFIGURACIÓN DE COLORES Y ESTILOS (Simulados)
// ══════════════════════════════════════════════
const C = {
darkBlue: "1B3A6B",
gold: "B8860B",
green: "1A5C2A",
caseBox: "FFF3CD",
connBox: "E8F4FD"
};

// ══════════════════════════════════════════════
// 2. FUNCIONES DE ESTRUCTURA (Ahora solo imprimen texto)
// ══════════════════════════════════════════════

// Simula la creación de un encabezado de capítulo
const chapter = (num, title, desc) => {
console.log(`\n=== ${num.toUpperCase()} ===`);
console.log(`TITULO: ${title.toUpperCase()}`);
console.log(`DESCRIPCIÓN: ${desc}`);
console.log("-".repeat(30));
};

// Simula la creación de un cuadro de texto (box)
const box = (title, content, colorName) => {
console.log(`\n[ CUADRO: ${title} ] (Color: ${colorName})`);
console.log(`| ${content}`);
console.log("-".repeat(30));
};

// Simula un párrafo normal
const p = (text) => {
console.log(`Párrafo: ${text}`);
};

// ══════════════════════════════════════════════
// 3. EJECUCIÓN DEL CONTENIDO (Lógica de tu Guía)
// ══════════════════════════════════════════════

console.log("INICIANDO PREVISUALIZACIÓN DE LA GUÍA LEGAL...");
console.log("===============================================");

// Ejemplo de uso de la lógica que tenías en el documento:

chapter(
"Capítulo 1",
"La Personalidad Civil",
"Estudio sobre el inicio y fin de la existencia humana legal."
);

p("La personalidad civil comienza con el nacimiento y termina con la muerte; sin embargo, al que está por nacer se le considera nacido para todo lo que le favorezca.");

box(
"CONCEPTO CLAVE",
"La capacidad de ejercicio se adquiere a los 18 años. Los menores de edad tienen capacidad de goce pero no de ejercicio.",
"Celeste/Conexión"
);

box(
"CASO PRÁCTICO",
"Si una persona desaparece sin dejar rastro, se puede solicitar la declaratoria de ausencia tras cumplirse los plazos legales.",
"Amarillo/Alerta"
);

console.log("\n===============================================");
console.log("PROCESO FINALIZADO");
