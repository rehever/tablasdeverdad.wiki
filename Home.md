``<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Tabla de Verdad</title>
<script>
function generateTruthTable() {
    const input = document.getElementById('expressionInput').value;
    // Extraer variables únicas y ordenarlas
    const variables = Array.from(new Set(input.match(/[A-Z]/g))).sort();
    const table = document.getElementById('truthTable');

    // Limpiar tabla anterior
    table.innerHTML = '';

    // Crear y agregar la fila de encabezado
    let header = '<tr>';
    variables.forEach(variable => {
        header += `<th>${variable}</th>`;
    });
    header += '<th>Resultado</th></tr>';
    table.innerHTML += header;

    // Calcular y agregar las filas de la tabla de verdad
    const numCombinations = Math.pow(2, variables.length);
    for (let i = 0; i < numCombinations; i++) {
        let row = '<tr>';
        let env = {};

        // Establecer el entorno con los valores actuales de las variables
        variables.forEach((variable, index) => {
            const value = Boolean((i >> index) & 1);
            env[variable] = value;
            row += `<td>${value}</td>`;
        });

        // Evaluar la expresión en el entorno actual
        const expression = input.replace(/[A-Z]/g, match => env[match] ? "true" : "false");
        const result = eval(expression);
        row += `<td>${result}</td></tr>`;
        table.innerHTML += row;
    }
}
</script>
</head>
<body>
<h1>Generador de Tabla de Verdad</h1>
<p>Ingrese la expresión lógica utilizando A, B (operadores: AND -> &&, OR -> ||, NOT -> !):</p>
<input type="text" id="expressionInput" placeholder="Ejemplo: !(A && B)">
<button onclick="generateTruthTable()">Generar Tabla de Verdad</button>
<table id="truthTable" border="1">
</table>
</body>
</html>
