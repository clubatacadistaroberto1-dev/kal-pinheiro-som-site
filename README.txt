Kal Pinheiro Som e Eventos - site (versão pronta)
Files:
- index.html : site completo (vitrine, agendamento via WhatsApp, modal Pix with QR and copy key)
Notes:
- WhatsApp number: +55 11 99816-6892
- Pix key (CPF): 277.932.968-85 (internal raw key: 27793296885)
- The QR code is generated via https://api.qrserver.com and encodes a simple text payload with the Pix key and owner.
  If you prefer a bank-compatible EMV Pix QR (which many apps recognize to pre-fill payment without typing the key),
  I can generate the EMV payload version and replace the QR.
How to publish:
- Upload index.html to Netlify (drag-and-drop) or GitHub Pages (push repo then Settings > Pages).