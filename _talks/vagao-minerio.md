<div style="text-align: center; margin: 30px 0;">
  <svg viewBox="0 0 600 320" width="100%" style="max-width: 550px; background-color: #fafafa; border-radius: 10px; border: 1px solid #ddd; box-shadow: 0 2px 5px rgba(0,0,0,0.05);">
    
    <!-- Chão horizontal -->
    <line x1="20" y1="280" x2="580" y2="280" stroke="#333" stroke-width="3" />
    
    <!-- Rampa (Declive) perfeitamente desenhada -->
    <polygon points="50,164 250,280 50,280" fill="#e8f5e9" stroke="#333" stroke-width="2" />
    
    <!-- Linha de altura tracejada -->
    <line x1="50" y1="164" x2="50" y2="280" stroke="#7f8c8d" stroke-width="2" stroke-dasharray="5,5" />
    
    <!-- Símbolo de ângulo reto na altura -->
    <polyline points="50,270 60,270 60,280" fill="none" stroke="#7f8c8d" stroke-width="1" />

    <!-- Ângulo Theta -->
    <path d="M 90 280 A 40 40 0 0 0 84.6 260" fill="none" stroke="#333" stroke-width="2" />
    <text x="100" y="265" font-size="18" font-style="italic" fill="#333">θ</text>
    
    <!-- Labels de distância e altura -->
    <text x="30" y="225" font-size="16" font-style="italic" fill="#333">h</text>
    <text x="115" y="195" font-size="16" font-style="italic" fill="#333" transform="rotate(-30 115 195)">L₁</text>
    <text x="380" y="265" font-size="16" font-style="italic" fill="#333">L₂</text>
    
    <!-- Vagão de Minério (Bloco com rodas, alinhado à rampa) -->
    <g transform="translate(90, 187) rotate(-30)">
      <!-- Corpo do vagão -->
      <path d="M -22 -12 L 22 -12 L 16 14 L -16 14 Z" fill="#2c3e50" stroke="#000" stroke-width="1.5" />
      <!-- Rodas -->
      <circle cx="-10" cy="16" r="6" fill="#e74c3c" stroke="#000" stroke-width="1"/>
      <circle cx="10" cy="16" r="6" fill="#e74c3c" stroke="#000" stroke-width="1"/>
      <!-- Eixos -->
      <line x1="-10" y1="10" x2="-10" y2="16" stroke="#000" stroke-width="2"/>
      <line x1="10" y1="10" x2="10" y2="16" stroke="#000" stroke-width="2"/>
      <!-- Massa M -->
      <text x="0" y="-20" font-size="16" font-weight="bold" fill="#2c3e50" text-anchor="middle">M</text>
    </g>
    
    <!-- Amortecedor (Parede e Mola) -->
    <g transform="translate(510, 280)">
      <!-- Parede fixa -->
      <rect x="30" y="-80" width="20" height="80" fill="#7f8c8d" stroke="#333" stroke-width="1"/>
      <!-- Mola -->
      <path d="M 0 0 L 5 -10 L 10 0 L 15 -10 L 20 0 L 25 -10 L 30 -5" fill="none" stroke="#333" stroke-width="2" />
      <!-- Prato do amortecedor -->
      <line x1="-5" y1="-15" x2="-5" y2="5" stroke="#333" stroke-width="4" stroke-linecap="round"/>
      <!-- Label -->
      <text x="15" y="-30" font-size="12" fill="#333" text-anchor="middle">Amortecedor</text>
    </g>

  </svg>
</div>
