# Produkční prostředí

## Prerekvizity

Pro provolávání rozhraní na produkčním prostředí jsou potřeba přístupové údaje (*username + password*), které se liší od těch pro přístup na testovací prostředí. Získat je můžete stejnou cestou jako ty pro přístup na testovací rozhraní (viz výše).

## Prostředí

o   Produkční prostředí je dostupné na https://api.homecredit.cz/ (SK: https://api.homecredit.sk/)

o   Vzorový GET request by tak mohl být směrován např. na  [https://api.homecredit.cz/*authentication/v1/partner*](https://apicz-test.homecredit.net/verdun-train/authentication/v1/partner) (SK: [https://api.homecredit.sk/*authentication/v1/partner*](https://apicz-test.homecredit.net/verdun-train/authentication/v1/partner))

o   Zda je produkční prostředí funkční (a není na něm např. technická odstávka) lze zjistit pomocí health check endpointu https://api.homecredit.cz/financing/v1/health (SK: [https://api.homecredit.sk/financing/v1/health](https://api.homecredit.cz/financing/v1/health)) (viz TD)

## Kalkulačka splátek

Na produkci existují 3 hlavní způsoby, jak implementovat kalkulačku splátek:

1. Zcela vlastní řešení postavené na kalkulačních endpointech (viz TD) – vývojově nejnáročnější

2. Částečně vlastní řešení, kdy vlastní backend e-shopu využívá javascriptový widget od Home Creditu, který obstarává frontendovou část, výpočet vhodných nabídek a na základě výsledku připravuje podklady backendu e-shopu pro provolání endpointu na vytvoření žádosti o úvěr (viz TD) – snazší vývoj

3. Home Creditem vystavená externí kalkulačka splátek – kromě zabezpečení přesměrování klienta na stránku pro kalkulaci splátek a zpět, jde o řešení bez vývoje è vzorová URI k přesměrování může vypadat např. **https://kalkulacka.homecredit.cz?productSetCode=COCHCONL&price=100000&downPayment=5000&apiKey=buhGztsSbU2Evsx57tYn&fixDownPayment=true** (SK: **https://kalkulacka.homecredit.sk?productSetCode=COCHCONL&price=100000&downPayment=5000&apiKey=buhGztsSbU2Evsx57tYn&fixDownPayment=true**), kde jednotlivé parametry znamenají:

   - productSetCode* – kód produktové sady, kterou máte obchodně domluvenou s Home Creditem

   - *price* – financovaná částka nákupu (tedy finální cena po odečtení případné akontace placené zákazníkem přímo) v haléřích/centech

   - *downPayment* – akontace v haléřích/centech

   - *apiKey - přidělený API klíč*

   - *fixDownPayment* – pokud je *true*, podpora akontace v kalkulačce je vypnutá (vždy nulová), pokud *false*, akontace je podporována



Javascriptový widget pro řešení kalkulačky splátek číslo 2. je k dispozici na adrese https://github.com/homecreditcz/widget-calculator

 

*Případné chyby z produkčního prostředí, prosím, hlásit skrz* [helpdesk@homecredit.cz](