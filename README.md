# 📅 Planificación Técnica y Bitácora de Ingeniería - GVP Inventario

Este documento detalla la planificación del desarrollo e implementación del sistema **GVP-Inventario** (InnovaProyect) a lo largo de 4 meses (**16 semanas del 16 de febrero al 16 de junio**).

Abarca las fases de **Levantamiento de Base de Datos**, **Configuración del Servidor y Backend**, **Desarrollo del Frontend (Glassmorphism)** y las **Bitácoras de Discusión Técnica y Retrospectivas** del equipo de desarrollo.

---

## 📊 Vista de Gantt de Ingeniería

> [!TIP]
> Para una experiencia interactiva premium con glows de color, animaciones de escala y tooltips emergentes que describen los componentes técnicos al pasar el cursor, abre el archivo [cronograma.html](file:///c:/Users/Kirit/Documents/GVP-Inventario-InnovaProyect/cronograma.html) en tu navegador web.

A continuación se muestra la tabla detallada del desglose de ingeniería por semanas, optimizada al 100% de ancho de pantalla, con los **IDs de Especificación Técnica (TS)**, **Fechas de Calendario** y la distinción de estados por color:

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif; color: #374151; font-size: 13px; border: 1px solid #e5e7eb; table-layout: fixed;">
  <thead>
    <!-- Meses -->
    <tr style="background-color: #f3f4f6; border-bottom: 2px solid #d1d5db;">
      <th style="padding: 12px 16px; font-weight: bold; text-align: left; border: 1px solid #e5e7eb; width: 36%;">Módulo / Levantamiento Tecnológico</th>
      <th colspan="4" style="padding: 10px; font-weight: bold; text-align: center; border: 1px solid #e5e7eb; background-color: #ecfdf5; color: #065f46; width: 16%;">1er Mes (16 Feb – 16 Mar)</th>
      <th colspan="4" style="padding: 10px; font-weight: bold; text-align: center; border: 1px solid #e5e7eb; background-color: #eff6ff; color: #1e40af; width: 16%;">2do Mes (17 Mar – 16 Abr)</th>
      <th colspan="4" style="padding: 10px; font-weight: bold; text-align: center; border: 1px solid #e5e7eb; background-color: #faf5ff; color: #6b21a8; width: 16%;">3er Mes (17 Abr – 16 May)</th>
      <th colspan="4" style="padding: 10px; font-weight: bold; text-align: center; border: 1px solid #e5e7eb; background-color: #fffbeb; color: #92400e; width: 16%;">4to Mes (17 May – 16 Jun)</th>
    </tr>
    <!-- Semanas -->
    <tr style="background-color: #f9fafb; text-align: center; font-size: 11px; color: #6b7280; border-bottom: 1px solid #e5e7eb;">
      <th style="padding: 8px 16px; text-align: left; border: 1px solid #e5e7eb; font-weight: 600; width: 36%;">Identificador & Plan de Ingeniería</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%;">S1</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%;">S2</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%;">S3</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%; color: #059669; font-weight: bold;">S4</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%;">S5</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%;">S6</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%; color: #2563eb; font-weight: bold;">S7</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%; color: #2563eb; font-weight: bold;">S8</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%;">S9</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%;">S10</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%; color: #6b21a8; font-weight: bold;">S11</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%; color: #6b21a8; font-weight: bold;">S12</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%; color: #d97706; font-weight: bold;">S13</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%; color: #d97706; font-weight: bold;">S14</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%; color: #d97706; font-weight: bold;">S15</th>
      <th style="padding: 6px; border: 1px solid #e5e7eb; width: 4%; color: #d97706; font-weight: bold;">S16</th>
    </tr>
  </thead>
  <tbody>
    <!-- 1. Planificación y Levantamiento -->
    <tr style="background-color: #f0fdf4;">
      <td style="padding: 10px 16px; font-weight: bold; color: #166534; border: 1px solid #e5e7eb; width: 36%;">1. Planificación, DB & Entornos</td>
      <td colspan="16" style="border: 1px solid #e5e7eb; background-color: #f9fafb;"></td>
    </tr>
    <!-- DB MySQL -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #ecfdf5; color: #047857; border: 1px solid #a7f3d0; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-01</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Base de Datos] Modelado Relacional & Tablas</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 16 Feb – 01 Mar (S1 a S2)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-01 (S1): 16 Feb - 22 Feb"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-01 (S2): 23 Feb - 01 Mar"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>
    <!-- UI UX Glassmorphism -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #ecfdf5; color: #047857; border: 1px solid #a7f3d0; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-02</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Frontend] UI Glassmorphism & Temas HSL</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 23 Feb – 08 Mar (S2 a S3)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-02 (S2): 23 Feb - 01 Mar"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-02 (S3): 02 Mar - 08 Mar"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>
    <!-- Laravel Vite Setup -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #ecfdf5; color: #047857; border: 1px solid #a7f3d0; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-03</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Backend] Entorno Laravel, Node & Vite</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 02 Mar – 08 Mar (S3)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-03 (S3): 02 Mar - 08 Mar"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>

    <!-- 2. Sprint 1 -->
    <tr style="background-color: #eff6ff;">
      <td style="padding: 10px 16px; font-weight: bold; color: #1e40af; border: 1px solid #e5e7eb; width: 36%;">2. Sprint 1: Acceso, Roles & Ambientes</td>
      <td colspan="16" style="border: 1px solid #e5e7eb; background-color: #f9fafb;"></td>
    </tr>
    <!-- Registrar Almacenes -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #eff6ff; color: #1d4ed8; border: 1px solid #bfdbfe; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-04</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[CRUD Areas] Lógica de Áreas/Almacenes</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 09 Mar – 16 Mar (S4)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-04 (S4): 09 Mar - 16 Mar"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>
    <!-- Roles RBAC -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #eff6ff; color: #1d4ed8; border: 1px solid #bfdbfe; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-05</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[RBAC] Estructura Roles & Middleware</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 09 Mar – 23 Mar (S4 a S5)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-05 (S4): 09 Mar - 16 Mar"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-05 (S5): 17 Mar - 23 Mar"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>
    <!-- Granular Access -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #eff6ff; color: #1d4ed8; border: 1px solid #bfdbfe; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-06</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Granular] Accesos por Aula (Pivot & @can)</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 17 Mar – 30 Mar (S5 a S6)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-06 (S5): 17 Mar - 23 Mar"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-06 (S6): 24 Mar - 30 Mar"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>

    <!-- 3. Sprint 2 -->
    <tr style="background-color: #faf5ff;">
      <td style="padding: 10px 16px; font-weight: bold; color: #6b21a8; border: 1px solid #e5e7eb; width: 36%;">3. Sprint 2: Incidencias & Módulo de Recursos</td>
      <td colspan="16" style="border: 1px solid #e5e7eb; background-color: #f9fafb;"></td>
    </tr>
    <!-- Usuarios -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #f5f3ff; color: #6d28d9; border: 1px solid #ddd6fe; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-07</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Usuarios] Control Docentes/Técnicos</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 31 Mar – 16 Abr (S7 a S8)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-07 (S7): 31 Mar - 06 Abr"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-07 (S8): 07 Abr - 16 Abr"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>
    <!-- Recursos CRUD -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #f5f3ff; color: #6d28d9; border: 1px solid #ddd6fe; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-08</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Recursos] Refactorización & CRUD Completo</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 31 Mar – 16 Abr (S7 a S8)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-08 (S7): 31 Mar - 06 Abr"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-08 (S8): 07 Abr - 16 Abr"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>
    <!-- Buscador e Incidencias -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #f5f3ff; color: #6d28d9; border: 1px solid #ddd6fe; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-09</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Filtros] Buscador "Mis Incidencias" Glass</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 31 Mar – 23 Abr (S7 a S9)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-09 (S7): 31 Mar - 06 Abr"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-09 (S8): 07 Abr - 16 Abr"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-09 (S9): 17 Abr - 23 Abr"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>
    <!-- Reportar Incidencias -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #f5f3ff; color: #6d28d9; border: 1px solid #ddd6fe; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-10</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Reportes] Fincas, Fallas & Consistencia</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 07 Abr – 30 Abr (S8 a S10)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-10 (S8): 07 Abr - 16 Abr"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-10 (S9): 17 Abr - 23 Abr"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-10 (S10): 24 Abr - 30 Abr"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>

    <!-- 4. Sprint 3 -->
    <tr style="background-color: #fdf2f8;">
      <td style="padding: 10px 16px; font-weight: bold; color: #be185d; border: 1px solid #e5e7eb; width: 36%;">4. Sprint 3: Transacciones de Stock & Flujos UI</td>
      <td colspan="16" style="border: 1px solid #e5e7eb; background-color: #f9fafb;"></td>
    </tr>
    <!-- Movimientos -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #fdf2f8; color: #be185d; border: 1px solid #fbcfe8; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-11</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Movimientos] Ajuste de Stock en DB</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 01 May – 16 May (S11 a S12)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-11 (S11): 01 May - 07 May"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-11 (S12): 08 May - 16 May"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>
    <!-- GlassSelect -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #fdf2f8; color: #be185d; border: 1px solid #fbcfe8; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-12</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[GlassSelect] Selección en Modales Translúcidos</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 01 May – 16 May (S11 a S12)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-12 (S11): 01 May - 07 May"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #10b981; width: 4%;" title="TS-12 (S12): 08 May - 16 May"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>
    <!-- UI Fix -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #fdf2f8; color: #be185d; border: 1px solid #fbcfe8; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-13</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[UI Fix] Flujo de Modales & Solución Z-Index</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 24 May – 06 Jun (S14 a S15)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #f97316; width: 4%;" title="TS-13 (S14): 24 May - 30 May (Periodo de Espera)"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #f97316; width: 4%;" title="TS-13 (S15): 31 May - 06 Jun (Periodo de Espera)"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>

    <!-- 5. Cierre -->
    <tr style="background-color: #fffbeb;">
      <td style="padding: 10px 16px; font-weight: bold; color: #92400e; border: 1px solid #e5e7eb; width: 36%;">5. Cierre & Pruebas QA</td>
      <td colspan="16" style="border: 1px solid #e5e7eb; background-color: #f9fafb;"></td>
    </tr>
    <!-- Auditoria -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #fffbeb; color: #b45309; border: 1px solid #fde68a; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-14</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Auditoría] Penetración & Validación APIs</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 17 May – 30 May (S13 a S14)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #f97316; width: 4%;" title="TS-14 (S13): 17 May - 23 May (Periodo de Espera)"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #f97316; width: 4%;" title="TS-14 (S14): 24 May - 30 May (Periodo de Espera)"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>
    <!-- Seeders -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #fffbeb; color: #b45309; border: 1px solid #fde68a; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-15</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Seeders] Poblamiento Masivo & Pruebas Faker</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 24 May – 06 Jun (S14 a S15)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #f97316; width: 4%;" title="TS-15 (S14): 24 May - 30 May (Periodo de Espera)"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #f97316; width: 4%;" title="TS-15 (S15): 31 May - 06 Jun (Periodo de Espera)"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>
    <!-- QA Integracion -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #fffbeb; color: #b45309; border: 1px solid #fde68a; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-16</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[QA/Puesta] QA de Integración & Producción</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 17 May – 06 Jun (S13 a S15)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #f97316; width: 4%;" title="TS-16 (S13): 17 May - 23 May (Periodo de Espera)"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #f97316; width: 4%;" title="TS-16 (S14): 24 May - 30 May (Periodo de Espera)"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #f97316; width: 4%;" title="TS-16 (S15): 31 May - 06 Jun (Periodo de Espera)"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>

    <!-- 6. Entrega Final -->
    <tr style="background-color: #f0fdfa;">
      <td style="padding: 10px 16px; font-weight: bold; color: #0f766e; border: 1px solid #e5e7eb; width: 36%;">6. Entrega Final & Soporte</td>
      <td colspan="16" style="border: 1px solid #e5e7eb; background-color: #f9fafb;"></td>
    </tr>
    <!-- Docu -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #f0fdfa; color: #0f766e; border: 1px solid #99f6e4; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-17</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Docu] Especificaciones de APIs & DB</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 31 May – 06 Jun (S15)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #f97316; width: 4%;" title="TS-17 (S15): 31 May - 06 Jun (Periodo de Espera)"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
    </tr>
    <!-- Soporte -->
    <tr>
      <td style="padding: 8px 12px; border: 1px solid #e5e7eb; width: 36%;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <span style="padding: 2px 6px; background-color: #f0fdfa; color: #0f766e; border: 1px solid #99f6e4; font-size: 10px; font-family: monospace; border-radius: 4px; font-weight: bold; flex-shrink: 0;">TS-18</span>
          <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">
            <span style="display: block; font-weight: 600; font-size: 13px; color: #1f2937;">[Soporte] Monitoreo de Logs & Soporte Activo</span>
            <span style="display: block; font-size: 10px; color: #6b7280; margin-top: 2px;">📅 31 May – 16 Jun (S15 a S16)</span>
          </div>
        </div>
      </td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; width: 4%;"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #f97316; width: 4%;" title="TS-18 (S15): 31 May - 06 Jun (Periodo de Espera)"></td>
      <td style="padding: 2px; border: 1px solid #e5e7eb; background-color: #f97316; width: 4%;" title="TS-18 (S16): 07 Jun - 16 Jun (Periodo de Espera)"></td>
    </tr>
  </tbody>
</table>

<div style="margin-top: 16px; display: flex; align-items: center; gap: 20px; font-size: 12px; color: #4b5563;">
  <span style="display: flex; align-items: center; gap: 6px;">
    <span style="width: 14px; height: 14px; background-color: #10b981; border-radius: 3px; display: inline-block;"></span> Actividad Planificada (S1 a S12)
  </span>
  <span style="display: flex; align-items: center; gap: 6px;">
    <span style="width: 14px; height: 14px; background-color: #f97316; border-radius: 3px; display: inline-block;"></span> Periodo Sin Actividad / Espera (S13 a S16)
  </span>
</div>

---

## 📅 Desglose de Ingeniería de Sistemas y Levantamiento

### 1er Mes (16 Feb – 16 Mar): Levantamiento del Servidor, DB y Entornos
*   **TS-01 (Diseño Relacional - S1 a S2):** *16 de Febrero al 01 de Marzo*
    *   *S1 (16 Feb – 22 Feb):* Creación del diagrama conceptual Entidad-Relación (MySQL). Estructura de las llaves primarias, foráneas y cardinalidad de Ambientes (`almacenes`), `recursos`, e `incidencias`.
    *   *S2 (23 Feb – 01 Mar):* Creación del campo `tipo_acceso` en la relación pivot `almacen_user` para autorizaciones locales.
*   **TS-02 (UI Glassmorphism - S2 a S3):** *23 de Febrero al 08 de Marzo*
    *   *S2 (23 Feb – 01 Mar):* Maquetación y configuración de variables HSL translúcidas para el estilo Glassmorphic. Diseño del archivo `.glass-panel` con desenfoque de fondo CSS.
    *   *S3 (02 Mar – 08 Mar):* Diseño de micro-animaciones en escala sobre elementos del dashboard y transiciones.
*   **TS-03 (Entornos de Trabajo - S3):** *02 de Marzo al 08 de Marzo*
    *   *S3 (02 Mar – 08 Mar):* Instalación y setup de Laravel 10+, configuración del archivo `.env`, conexión a MySQL. Configuración de Node.js e integración de Vite con Tailwind CSS.

### 2do Mes (17 Mar – 16 Abr): Roles Granulares e Inventario de Recursos
*   **TS-04 (CRUD Almacenes - S4):** *09 de Marzo al 16 de Marzo*
    *   *S4 (09 Mar – 16 Mar):* Desarrollo del controlador `AlmacenController` y rutas de recursos. Vistas Blade translúcidas para registrar, editar y listar ambientes educativos.
*   **TS-05 (Estructura de Roles - S4 a S5):** *09 de Marzo al 23 de Marzo*
    *   *S4 (09 Mar – 16 Mar):* Definición de Roles del sistema (Administrador, Director, Docente_Pip, Personal).
    *   *S5 (17 Mar – 23 Mar):* Creación e interceptación mediante el Middleware global de control de accesos `CheckRole`.
*   **TS-06 (Accesos Granulares - S5 a S6):** *17 de Marzo al 30 de Marzo*
    *   *S5 (17 Mar – 23 Mar):* Lógica granular `puedeGestionarAlmacen()` en el modelo `User` para verificar la tabla pivot.
    *   *S6 (24 Mar – 30 Mar):* Directivas `@can` en plantillas Blade de Almacenes para ocultar elementos según permisos específicos de aula.

### 3er Mes (17 Abr – 16 May): Buscador de Incidencias e Integración GlassSelect
*   **TS-07 (Control de Usuarios - S7 a S8):** *31 de Marzo al 16 de Abril*
    *   *S7 (31 Mar – 06 Abr):* UserController para administrar accesos y asignaciones de docentes a ambientes educativos.
    *   *S8 (07 Abr – 16 Abr):* Interfaz interactiva de perfiles y asignaciones de llaves.
*   **TS-08 (CRUD de Recursos - S7 a S8):** *31 de Marzo al 16 de Abril*
    *   *S7 (31 Mar – 06 Abr):* Migración de base de datos para refactorizar la antigua tabla "productos" a "recursos" físicos del aula de innovación.
    *   *S8 (07 Abr – 16 Abr):* Maquetación del panel CRUD de Recursos con categorización avanzada y efectos de cristal brillante.
*   **TS-09 (Buscador "Mis Incidencias" - S7 a S9):** *31 de Marzo al 23 de Abril*
    *   *S7 (31 Mar – 06 Abr):* Consultas optimizadas con Eloquent (`whereHas`) para filtrar incidencias asignadas.
    *   *S8 (07 Abr – 16 Abr):* Maquetación del formulario buscador y selectores de severidad en vidrio esmerilado.
    *   *S9 (17 Abr – 23 Abr):* Optimización responsiva para celulares y tablets del equipo de soporte.
*   **TS-10 (Registro de Fallas y Llaves - S8 a S10):** *07 de Abril al 30 de Abril*
    *   *S8 (07 Abr – 16 Abr):* Formulario para reportar daños por recursos y ambientes.
    *   *S9 (17 Abr – 23 Abr):* Validación cruzada para asegurar consistencia (el recurso debe pertenecer al ambiente educativo).
    *   *S10 (24 Abr – 30 Abr):* Implementación de Borrado Lógico con `SoftDeletes` para no perder reportes archivados.

### 4to Mes (17 May – 16 Jun): QA de Seguridad, Seeders y Soporte Activo (Periodo de Espera)
*   **TS-11 (Movimientos y Ajuste de Stock - S11 a S12):** *01 de Mayo al 16 de Mayo*
    *   *S11 (01 May – 07 May):* Adición del tipo 'ajuste' al enum de la tabla `movimientos` en MySQL. Desarrollo de lógica de transacciones en `MovimientoController`.
    *   *S12 (08 May – 16 May):* Historial de ajustes y firma obligatoria del técnico responsable.
*   **TS-12 (GlassSelect en Modales - S11 a S12):** *01 de Mayo al 16 de Mayo*
    *   *S11 (01 May – 07 May):* Componente interactivo `GlassSelect` en modales para selección transparente de recursos en stock.
    *   *S12 (08 May – 16 May):* Sincronización dinámica de cantidades disponibles del recurso según el ambiente escolar.
*   **TS-13 (UI Fix y Z-Index - S14 a S15 - Periodo de Espera):** *24 de Mayo al 06 de Junio*
    *   *S14 (24 May – 30 May):* Solución del solapamiento crítico de z-index donde el footer del modal tapaba al desplegable GlassSelect.
    *   *S15 (31 May – 06 Jun):* Configuración del modal backdrop overlay para habilitar interacción fluida en segundo plano.
*   **TS-14 (Auditoría de Roles - S13 a S14 - Periodo de Espera):** *17 de Mayo al 30 de Mayo*
    *   *S13 (17 May – 23 May):* Pruebas de seguridad e intrusión local en los endpoints de las APIs de recursos.
    *   *S14 (24 May – 30 May):* Protección con Laravel Policies de los métodos store, update y delete.
*   **TS-15 (Seeders Faker - S14 a S15 - Periodo de Espera):** *24 de Mayo al 06 de Junio*
    *   *S14 (24 May – 30 May):* Seeders complejos para poblar la base de datos de forma controlada y con gran volumen de transacciones ficticias.
    *   *S15 (31 May – 06 Jun):* Pruebas de estrés y tiempos de carga con un volumen de datos Faker masivo.
*   **TS-16 (QA de Integración & Despliegue - S13 a S15 - Periodo de Espera):** *17 de Mayo al 06 de Junio*
    *   *S13 (17 May – 23 May):* Pruebas QA de punta a punta del ciclo de vida de incidencias.
    *   *S14 (24 May – 30 May):* Configuración y despliegue del servidor de producción (Apache, PHP-FPM, caché).
    *   *S15 (31 May – 06 Jun):* Capacitación en vivo a docentes PIP y entrega de credenciales maestras.
*   **TS-17 (Documentación Técnica - S15 - Periodo de Espera):** *31 de Mayo al 06 de Junio*
    *   *S15 (31 May – 06 Jun):* Manuales de arquitectura de sistemas, diagramas de base de datos definitivos y especificaciones de endpoints API.
*   **TS-18 (Soporte y Estabilidad - S15 a S16 - Periodo de Espera):** *31 de Mayo al 16 de Junio*
    *   *S15 (31 May – 06 Jun):* Configuración y monitoreo de logs de excepciones de Laravel activos en caliente.
    *   *S16 (07 Jun – 16 Jun):* Optimización de consultas SQL lentas y depuración en base a la adopción real de los usuarios.

---

## 💬 Bitácoras de Discusiones de Ingeniería & Retrospectivas (Ficticias)

### 📌 1er Mes (Retrospectiva de Base de Datos y Permisos Pivot)
*   **Debate:** ¿Por qué estructurar la seguridad a nivel de registros locales (pivot) en lugar de roles del sistema?
*   **Resolución:** Si usábamos roles globales, no podíamos manejar que un Docente PIP tuviera permisos completos en el Aula A, pero fuera solo lector en el Aula B. Optamos por asociar un atributo `tipo_acceso` en la relación pivot `almacen_user`, permitiendo que el método `puedeGestionarAlmacen($almacenId, $tipoAcceso)` de Eloquent decida dinámicamente si el usuario puede o no editar el inventario local.

### 📌 2do Mes (Dilema del Cambio de Semántica a "Recursos")
*   **Debate:** El cliente solicitó a mitad del sprint cambiar la terminología de "Productos" a "Recursos". ¿Implicaciones?
*   **Resolución:** Hacer el renombre a nivel de base de datos implicaba riesgos de cascada. Decidimos crear una migración de refactorización limpia renombrando la tabla a `recursos`, actualizando el controlador principal a `RecursoController` y reemplazando las vistas Blade a `recursos/create.blade.php` para asegurar consistencia técnica en todo el repositorio.

### 📌 3er Mes (El z-index del componente GlassSelect)
*   **Debate:** El componente `GlassSelect` en el modal de ajuste físico de stock quedaba cortado o tapado por el pie del modal debido a los contextos de apilamiento en CSS.
*   **Resolución:** El modal principal tenía una clase de Tailwind con `overflow: hidden` que cortaba el dropdown flotante. Ajustamos el contenedor del `GlassSelect` a posicionamiento `relative`, elevamos su z-index a `50`, y eliminamos la restricción de desbordamiento, permitiendo que la lista desplegable de recursos flotara perfectamente por encima del backdrop oscuro.

### 📌 4to Mes (Retro de Adopción y Usabilidad de Incidencias - Periodo de Espera)
*   **Debate:** Durante la capacitación, los Docentes PIP se quejaron de que reportar una falla tomaba demasiados clics porque debían buscar el recurso manualmente por cada ambiente.
*   **Resolución:** En la semana S15, agregamos un acceso directo flotante en cada ambiente educativo llamado "Reporte Rápido de Falla", que precarga de forma automática el recurso con mayor índice de fallas registradas, reduciendo el proceso a solo 2 clics.
