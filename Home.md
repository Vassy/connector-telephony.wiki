Welcome to the connector-telephony wiki!

Долните настройки за за FreePBX 12 и Asterik 12:

В /usr/local/bin създайте копия на openerp_popup_timeout.sh с имена примерно odoo_line_1_popup_timeout.sh и odoo_line_1_popup_timeout.sh за линия 1 и 2.

В /etc/asterisk/extensions_custom.conf добавете:

;-----------------------------------------------begin----------------------------------------------------------

[from-trunk]

; ------------edin skript za vsichki linii------------------------

;exten => _.,1,AGI(/usr/local/bin/openerp_popup_timeout.sh)

;-------------otdelni skriptove za vsiaka linia-------------------

exten => 35932559001,1,AGI(/usr/local/bin/odoo_line_1_popup_timeout.sh)

exten => 35924114318,1,AGI(/usr/local/bin/odoo_line_2_popup_timeout.sh)

;--------------------------------------------------end----------------------------------------------------------


35932559001 и 35924114318 са имената на трънковете, заменете с вашите!

Останалото е тук -> http://www.akretion.com/open-source-contributions/openerp-asterisk-voip-connector