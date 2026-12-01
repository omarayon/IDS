#include <iostream>
#include <vector>
#include <string>
#include <iomanip>

struct Columna {
    std::string titulo;
    size_t ancho;
};

void imprimirEncabezadosTabla(const std::string& nombreTabla,
                              const std::vector<Columna>& columnas,
                              int filasVacias = 2) {
    if (columnas.empty()) return;

    std::cout << "\nTabla: " << nombreTabla << "\n";

    auto imprimirSeparador = [&](char esquina, char unionCol, char relleno) {
        std::cout << esquina;
        for (size_t i = 0; i < columnas.size(); ++i) {
            std::cout << std::string(columnas[i].ancho + 2, relleno);
            std::cout << (i + 1 < columnas.size() ? unionCol : esquina);
        }
        std::cout << "\n";
    };

    // Borde superior + encabezados + separador
    imprimirSeparador('+', '+', '-');
    std::cout << "|";
    for (const auto& col : columnas) {
        std::cout << " " << std::left << std::setw(static_cast<int>(col.ancho)) << col.titulo << " |";
    }
    std::cout << "\n";
    imprimirSeparador('+', '+', '-');

    // Filas vacias (solo estructura de tabla sin datos)
    for (int f = 0; f < filasVacias; ++f) {
        std::cout << "|";
        for (const auto& col : columnas) {
            std::cout << " " << std::string(col.ancho, ' ') << " |";
        }
        std::cout << "\n";
    }

    imprimirSeparador('+', '+', '-');
}

void imprimirColumnaEspecifica(const std::string& nombreTabla,
                               const Columna& columna,
                               int filasVacias = 2) {
    imprimirEncabezadosTabla(nombreTabla, { columna }, filasVacias);
}

int main() {
    std::vector<Columna> colsCentroTrabajo = {
        { "IdCentro", 12 },
        { "Nombre", 20 },
        { "Direccion", 22 }
    };

    std::vector<Columna> colsEmpleado = {
        { "IdEmpleado", 12 },
        { "Nombre", 20 },
        { "IdCentro", 12 }
    };

    std::vector<Columna> colsDirectivo = {
        { "IdDirectivo", 12 },
        { "IdEmpleado", 12 },
        { "Area", 20 }
    };

    // 1. Imprimir las 3 tablas con sus encabezados
    imprimirEncabezadosTabla("dbo.CentroTrabajo", colsCentroTrabajo, 2);
    imprimirEncabezadosTabla("dbo.Empleado", colsEmpleado, 2);
    imprimirEncabezadosTabla("dbo.Directivo", colsDirectivo, 2);

    // 2. Ejemplo de una columna en especifico
    std::cout << "\nColumna en especifico:\n";
    imprimirColumnaEspecifica("dbo.Empleado", { "Nombre", 20 }, 2);

    return 0;
}
