# PPL Plugin pro OpenCart

## Obsah
- [Stažení souboru](#stažení-souboru)
- [Instalace do OpenCart](#instalace-do-prestashop)
- [Nastavení přihlašovacích údajů](#nastavení-přihlašovacích-údajů)
- [Kontrola údajů](#kontrola-údajů)
- [Nastavení etiket](#nastavení-etiket)
- [Synchronizace stavů objednávek](#synchronizace-stavů-objednávek)
- [Tisk etiket](#tisk-etiket)
- [Zrušit zásilku](#zrušit-zásilku)
- [Objednání svozu](#objednání-svozu)

---

## Stažení souboru

Stáhněte si zip soubor s pluginem od PPL.  
<img width="1320" height="835" alt="image" src="https://github.com/user-attachments/assets/7d36cd96-d137-4501-8ba6-57f8d7488deb" />

---

## Instalace do OpenCart

Nahrajte a nainstalujte stažený zip soubor do OpenCart.

1. Klikněte v OpenCart na kategorii **„Extensions“** a poté **„Installer“**.

<img width="1868" height="528" alt="image" src="https://github.com/user-attachments/assets/486ff499-9891-4dd4-aedd-77ac08edf5ca" />


2. Klikněte na **„Upload“** a vyhledejte zip soubor s pluginem.


3. Po instalaci naleznete plugin na levé straně v nabídce Extensions -> Shipping. Do konfigurace pluginu se dostanete pomocí ikony tužky **„Edit“**

<img width="1842" height="562" alt="image" src="https://github.com/user-attachments/assets/a545ab96-5ebe-4380-baba-925875708d5b" />


4. V sekci **„Nastavení“** lze zadat přístupové údaje a údaje pro etiketu.

<img width="1035" height="247" alt="image" src="https://github.com/user-attachments/assets/3de3931f-4a4f-422e-8465-f4ab3e6f864a" />


---

## Nastavení přihlašovacích údajů

Po instalaci se zobrazí upozornění na nutnost zadat přihlašovací údaje, které obdržíte od PPL.  
Klikněte na **„přihlašovací údaje“** a zadejte je.

![image](https://github.com/user-attachments/assets/5fd443e9-dfe4-4e5d-a79c-684b50b987bc)


---

## Kontrola údajů

Po uložení údajů budete informováni, zda jsou správné a funkční.  
> ⚠️ Pokud údaje nebudou vyplněné, modul a dopravní služby nebudou fungovat.

![image](https://github.com/user-attachments/assets/db79d867-bb80-429e-b5b2-54d251569e90)


---

## Nastavení etiket

Údaje budou následně vloženy do nastavení etikety.  
Chybějící údaje budou oznámeny.

<img width="989" height="721" alt="image" src="https://github.com/user-attachments/assets/84055531-cfa3-45aa-a89e-b0c4f32e5e8d" />

---

## Synchronizace stavů objednávek

Nastavte, jak budou stavy objednávek synchronizovány během odesílání.  
Funguje na základě **cron úloh**.  
Maximální počet zásilek nastavte dle toho, zda je cron volán PrestaShopem, nebo samostatně.

![image](https://github.com/user-attachments/assets/69238509-cdfc-440a-84ec-c58ac93d68f1)

---

## Tisk etiket

Klikněte na detail objednávky, poté na **„K tisku“**. 

<img width="528" height="250" alt="image" src="https://github.com/user-attachments/assets/7d6279d8-4c6f-4585-a3d2-12e1e3c94169" />

To přidá zásilku do Tiskové dávky, do té se dostanete pomocí tlačítka "Nastavení" nebo v konfiguraci pluginu v sekci "Tisk"

<img width="1610" height="878" alt="image" src="https://github.com/user-attachments/assets/8909ead0-f868-4608-ade5-0be0019277c3" />



Možnosti tisku:
- 1× etiketa na stránku A4
- A4 – 4× etiketa (možnost výběru pozice na stránce)

<img width="1554" height="458" alt="image" src="https://github.com/user-attachments/assets/b2936714-c680-4c9a-aab4-1438fb8c27e2" />


> Poznámka: Pokud zásilka obsahuje více balíků, vygenerují se etikety pro každý zvlášť.  
> Formát lze změnit pomocí přepnutí formátu pomocí obrázku nebo dropdown výběru pozice.

<img width="742" height="312" alt="image" src="https://github.com/user-attachments/assets/c6f9d5a6-bff8-40fe-ba95-d2c6cd56768a" />


---

## Zrušit zásilku

Klikněte na **„Zrušit“**.

- Zásilka se v databázi PPL přepne na **„Storno“**
- Stav zásilky se automaticky aktualizuje po cca 5 minutách

<img width="528" height="250" alt="image" src="https://github.com/user-attachments/assets/57abb209-8407-479b-b472-ff50fbc366b8" />


---

## Objednání svozu

1. V levém menu klikněte na **„Svozy“ → „Objednat svoz“**
2. Vyplňte údaje a klikněte na **„Vytvořit a objednat svoz“**

<img width="1204" height="239" alt="image" src="https://github.com/user-attachments/assets/a4fdd40c-4ece-4300-9426-51d4213e6b52" />


Na stránce seznamu svozů:
- Klikněte na ikonu tří teček
- Zvolte **„Objednat“** nebo **„Zrušit“**, pokud chcete svoz zrušit

![image](https://github.com/user-attachments/assets/561b1a13-3b16-4c8d-9e00-5d93a869b98b)


![image](https://github.com/user-attachments/assets/35658021-ed79-418f-956e-5b8edc867f8f)


---
![image](https://github.com/user-attachments/assets/1ba66e96-0095-467e-bb87-6223dccd2837)


## Novinky

Sekce **Novinky** slouží k informování uživatelů o nejnovějších aktualizacích, vylepšeních a opravách v rámci pluginu.


## Odkazy

Zde naleznete odkazy na dokumentaci a další užitečné informace související s PPL Pluginem.


## Nahlásit problém

Tato sekce slouží k nahlášení problému týkajícího se pluginu. V případě, že máte nějaký problém, lze vyplnit Váš kontaktní e-mail a popsat svůj problém. Tlačítkem odeslat se k nám dostanou zmíněné údaje a výpis systémových logů, který nám pomůže v následném řešení. 

Tlačítkem Do schránky se zkopírují všechny údaje do Vaší schránky a ty nám potom můžete odeslat, jakýmkoliv způsobem uznáte za vhodné.

![image](https://github.com/user-attachments/assets/a02a481d-a8ea-42f4-b3a3-6d4bb22fcdcd)
