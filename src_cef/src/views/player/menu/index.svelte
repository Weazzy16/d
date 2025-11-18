<script>
    import './main.sass';
    import './main.css';
    import './inventory.css';
    import './fonts/inv/style.css';
    import './fonts/items/style.css';
    import './fonts/gamemenu/style.css';
    import './fonts/Gilroy/stylesheet.css';
    import './fonts/SFPro/stylesheet.css';
    import { translateText } from 'lang'
    export let visible;
    import { otherStatsData } from 'store/account'
    import { charData } from 'store/chars';

    import { charGender, charMoney, charGolod, charWater, charHealth, charArmor } from 'store/chars'
    import { executeClient } from 'api/rage'
    import { ItemType, ItemId, itemsInfo } from 'json/itemsInfo.js'
    
    import { clothesData, ItemToWeaponHash, WeaponHashToItem, stageItem, clearSlot, defaulSelectItem, defaulHoverItem, maxSlots, otherName, otherType, clothes, clothesId, clothesName, itemIdCaseToId } from './functions.js';
    import { format } from 'api/formatter'
    import wComponents from './wComponents.js';
    import wMaxHP from './wMaxHP.js';
    //import rangeslider from 'components/rangeslider/index'

    import { onMount } from 'svelte';
    import { spring } from 'svelte/motion';
    import './fonts/newinv/style.css'
    import { getPng } from './getPng.js'
// ✅ ПОДПИСКА НА ВЕС ИЗ charData

    const _rebuildTimers = {};
const REBUILD_DEBOUNCE_MS = 60; // уменьшите/увеличьте по опыту
    let activeItem = null; 
    let cdn = "https://cdn.majestic-files.com/public/master/static";

    import inventoryWeapons from 'json/inventoryweapons.js'
    

    let useVisible = -1;

    export let selectCharData;

    $: {
        if (useVisible != visible) {
            if (visible && $otherStatsData.Name) {
                selectCharData = $otherStatsData;
            } else if (visible && !$otherStatsData.Name && selectCharData !== $charData) {
                selectCharData = $charData;
            } else if (!visible && $otherStatsData.Name) {
                selectCharData = $charData;
                window.accountStore.otherStatsData ('{}');
            }
            useVisible = visible;
        }
    }

    // ========================
    // ✅ ФУНКЦИЯ РАЗМЕРА ПРЕДМЕТА
    // ========================
    function getItemSize(item, turnRotation = false) {
        const baseSize = 5.02778; // vh
        
        if (!item || !item.ItemId) {
            return `width: ${baseSize}vh; height: ${baseSize}vh;`;
        }
        
        const itemConfig = itemsInfo[item.ItemId] || {};
        const width = itemConfig.Width || 1;
        const height = itemConfig.Height || 1;
        const isTurned = item.isTurn || false;
        
        let resultWidth = width;
        let resultHeight = height;
        let transform = '';
        
        if (isTurned) {
            resultWidth = height;
            resultHeight = width;
            if (turnRotation) {
                transform = 'transform: rotate(90deg);';
            }
        }
        
        return `width: ${baseSize * resultWidth}vh; height: ${baseSize * resultHeight}vh; ${transform}`;
    }

    // ========================
    // ✅ ПРОВЕРКА МОЖНО ЛИ ПОЛОЖИТЬ
    // ========================
    function checkSlot(matrix, item, startX, startY) {
        if (!item || !matrix || !item.ItemId) return false;
        
        const itemConfig = itemsInfo[item.ItemId] || {};
        
        // ✅ УЧИТЫВАЕМ ПОВОРОТ
        const width = item.isTurn ? (itemConfig.Height || 1) : (itemConfig.Width || 1);
        const height = item.isTurn ? (itemConfig.Width || 1) : (itemConfig.Height || 1);
        
        // Проверяем границы
        if (startY + height > matrix.length || startX + width > (matrix[0]?.length || 0)) {
            return false;
        }
        
        // Проверяем занятость слотов
        for (let y = startY; y < startY + height; y++) {
            for (let x = startX; x < startX + width; x++) {
                const slotItem = matrix[y]?.[x];
                // Слот занят другим предметом (проверяем по SqlId чтобы игнорировать сам предмет)
                if (slotItem && slotItem.SqlId && slotItem.SqlId !== item.SqlId) {
                    return false;
                }
            }
        }
        
        return true;
    }
    // ========================
    // ✅ СОЗДАНИЕ МАТРИЦЫ
    // ========================
function createMatrix(arrayName) {
    let rows = 17, cols = 6;
    
    switch(arrayName) {
        case "other":
            rows = 19;
            break;
        case "backpack":
            rows = 6;
            break;
        case "inventory":
            rows = 17;
            break;
    }
    
    const matrix = Array(rows).fill(null).map(() => Array(cols).fill(null));
    
    const items = ItemsData[arrayName] || [];
    items.forEach((item) => {
        if (!item || !item.ItemId || item.ItemId === 0 || item.Index === undefined) return;
        
        // ✅ ЗАГЛУШКИ УЖЕ В items, ПРОСТО ПОМЕЧАЕМ КАК ЗАНЯТЫЕ
        if (item.Data?.startsWith("placeholder_")) {
            const x = item.Index % cols;
            const y = Math.floor(item.Index / cols);
            if (y < rows && x < cols) {
                matrix[y][x] = item; // Помечаем как занятую
            }
            return;
        }
        
        const x = item.Index % cols;
        const y = Math.floor(item.Index / cols);
        
        const itemConfig = itemsInfo[item.ItemId] || {};
        const width = item.isTurn ? (itemConfig.Height || 1) : (itemConfig.Width || 1);
        const height = item.isTurn ? (itemConfig.Width || 1) : (itemConfig.Height || 1);
        
        // ✅ ЗАПОЛНЯЕМ ВСЕ КЛЕТКИ
        for (let dy = 0; dy < height; dy++) {
            for (let dx = 0; dx < width; dx++) {
                const checkY = y + dy;
                const checkX = x + dx;
                if (checkY < rows && checkX < cols) {
                    matrix[checkY][checkX] = item;
                }
            }
        }
    });
    
    return matrix;
}
// ✅ ФУНКЦИЯ ОЧИСТКИ ЗАГЛУШЕК
function clearPlaceholders(arrayName) {
    ItemsData[arrayName] = ItemsData[arrayName].map(item => {
        if (item && item.Data?.startsWith("placeholder_")) {
            return { ...clearSlot };
        }
        return item;
    });
}

// ✅ ФУНКЦИЯ ПЕРЕСОЗДАНИЯ МАТРИЦЫ (ОЧИЩАЕТ СТАРЫЕ ЗАГЛУШКИ И СОЗДАЁТ НОВЫЕ)
// Замените существующую функцию rebuildMatrix(arrayName) на эту реализацию
// Отладочная и защищённая версия rebuildMatrix
// Отладочная и защищённая версия rebuildMatrix
function scheduleRebuild(arrayName) {
    if (_rebuildTimers[arrayName]) clearTimeout(_rebuildTimers[arrayName]);
    _rebuildTimers[arrayName] = setTimeout(() => {
        _rebuildTimers[arrayName] = null;
        rebuildMatrixAtomic(arrayName);
    }, REBUILD_DEBOUNCE_MS);
}
let _lastRebuildHash = {}; // ✅ Хранит хеш последнего состояния

// Новая безопасная atomic-версия rebuildMatrix
function rebuildMatrixAtomic(arrayName) {
    try {
        console.log(`[REBUILD] atomic rebuild start for ${arrayName}`);
        
        let rows = 17, cols = 6;
        if (arrayName === "other") rows = 19;
        if (arrayName === "backpack") rows = 6;

        const maxSlot = arrayName === "inventory" ? 102 :
                        arrayName === "backpack" ? 48 :
                        arrayName === "other" ? 114 : 102;

        // ✅ СОЗДАЁМ ПУСТОЙ МАССИВ
        const newArr = Array(maxSlot).fill(null).map(() => ({ ...clearSlot }));
        
        // ✅ ПОЛУЧАЕМ ИСТОЧНИК ДАННЫХ
        const src = ItemsData[arrayName] || [];
        console.log(`[REBUILD] Source data for ${arrayName}:`, src.filter(i => i.ItemId && i.ItemId !== 0));
        
        // ✅ РАЗМЕЩАЕМ ПРЕДМЕТЫ НА ИХ ИСХОДНЫХ ПОЗИЦИЯХ
        src.forEach((item, index) => {
            if (!item || !item.ItemId || item.ItemId === 0) return;
            
            const targetIndex = item.Index !== undefined ? item.Index : index;
            console.log(`[REBUILD] Placing ItemId=${item.ItemId} at targetIndex=${targetIndex}`);
            
            if (targetIndex >= 0 && targetIndex < maxSlot) {
                newArr[targetIndex] = { ...item };
                
                // ✅ СОЗДАЁМ ЗАГЛУШКИ (ТОЛЬКО ДЛЯ ИНВЕНТАРЯ И РЮКЗАКА!)
                if ((arrayName === "inventory" || arrayName === "backpack") && !item.Data?.startsWith("placeholder_")) {
                    const itemConfig = itemsInfo[item.ItemId] || {};
                    const itemWidth = item.isTurn ? (itemConfig.Height || 1) : (itemConfig.Width || 1);
                    const itemHeight = item.isTurn ? (itemConfig.Width || 1) : (itemConfig.Height || 1);
                    
                    if (itemWidth > 1 || itemHeight > 1) {
                        const startX = targetIndex % cols;
                        const startY = Math.floor(targetIndex / cols);
                        
                        for (let dy = 0; dy < itemHeight; dy++) {
                            for (let dx = 0; dx < itemWidth; dx++) {
                                if (dx === 0 && dy === 0) continue;
                                
                                const placeholderIndex = (startY + dy) * cols + (startX + dx);
                                if (placeholderIndex < maxSlot && placeholderIndex >= 0) {
                                    newArr[placeholderIndex] = {
                                        ...clearSlot,
                                        Data: `placeholder_${targetIndex}`
                                    };
                                }
                            }
                        }
                    }
                }
            } else {
                console.error(`[REBUILD] targetIndex ${targetIndex} out of range!`);
            }
        });

        // ✅ ПРИСВАИВАЕМ ГОТОВУЮ СТРУКТУРУ
        ItemsData[arrayName] = newArr;

        if (arrayName === "inventory" || arrayName === "backpack") {
            recalculateWeight(arrayName);
        }

        const finalItems = newArr.filter(i => i.ItemId && i.ItemId !== 0);
        const placeholders = newArr.filter(i => i.Data && i.Data.startsWith("placeholder_"));
        
        console.log(`[REBUILD] ${arrayName} done: ${finalItems.length} items, ${placeholders.length} placeholders`);
        console.log(`[REBUILD] Final items:`, finalItems);
    } catch (e) {
        console.error('[REBUILD] atomic rebuild error', e);
    }
}

    let slotSize = 0;
    

    let selcetinv = false;

    const onSelectedInv = (type) => {
        selcetinv = type;
    }

    let searchText = "";

    let itemsWithDataCount = 0;

    $: itemsWithDataCount = ItemsData["other"].filter(item => item.ItemId && window.getItem(item.ItemId)).length;
// ✅ ПОСЛЕ let maxBackpackWeight = 30;
let warehouseVisible = false; // Видимость склада
let warehouseItems = [];      // Предметы склада
let warehouseWeight = 0;      // Вес склада
let warehouseCapacity = 100;  // Макс. вес склада
let warehouseTitle = "";      // Название склада
let trunkMaxWeight = 40000;
    let
        fastSlots = [1, 2, 3],
        clickTime = 0,
        invOpacity = 1,
        invOldOpacity = -1,
        ItemStack = -1,
        StackValue = 1,
        tradeMoney = "",
        useInventoryArea = false,
        mouseLeaveSelectedItem = false,
        mainInventoryArea = false,
        selectItem = defaulSelectItem,
        hoverItem = defaulHoverItem,
        infoItem = defaulHoverItem,
        isMoveBlock = false,
        isDragging = false,
        moveBlock = {
            accessories: [null, null],
            inventory: [null, null],
            backpack: [null, null],
            other: [null, null],
            fastSlots: [null, null],
            trade: [null, null],
            with_trade: [null, null],
        },
        ItemsData = {
            accessories: Array(maxSlots.accessories).fill(clearSlot),
            inventory: Array(maxSlots.inventory).fill(clearSlot),
            backpack: Array(maxSlots.backpack).fill({ ...clearSlot, use: false }),
            other: Array(maxSlots.other).fill(clearSlot),
            fastSlots: Array(maxSlots.fastSlots).fill(clearSlot),
            trade: Array(maxSlots.trade).fill(clearSlot),
            with_trade: Array(maxSlots.with_trade).fill(clearSlot),
        },
        SlotToPrice = [],
        tradeInfo = {
            Active: false,
            
            YourStatus: false,
            YourStatusChange: false,
            YourMoney: 0,

            WithName: "Deluxe",
            WithStatus: false,
            WithStatusChange: false,
            WithMoney: 0
        },
        PlayerInfo = {
            Sex: 0,
            Name: "",
            Backpack: false
        },
        OtherInfo = {
            Id: 0,
            Name: "",
        },
        OtherItemId = 0,
        OtherSqlId = 0,
        isArmyCar = false,
        isInVehicle = false;

    /* Functions */
    let coords = spring({ x: 0, y: 0 }, {
        stiffness: 1.0,
        damping: 1.0
    });

const Close = () => {
    tradeInfo = {
        Active: false,
        
        YourStatus: false,		 	// Статус готовности обмена
        YourStatusChange: false, 	// Нажата кнопка "Обмен"
        YourMoney: "",

        WithName: "Deluxe",			// Имя игрока, с которым вы обмениваетесь
        WithStatus: false,			// Статус готовности обмена игрока, с которым вы обмениваетесь
        WithStatusChange: false, 	// Нажата кнопка "Обмен"
        WithMoney: ""
    }
    OtherInfo.Id = otherType.None;
    OtherInfo.Name = "";
    ItemsData.other = Array(maxSlots.other).fill(clearSlot);
    ItemsData.trade = Array(maxSlots.trade).fill(clearSlot);
    ItemsData.with_trade = Array(maxSlots.with_trade).fill(clearSlot);

    if (invOldOpacity != -1) {
        invOpacity = invOldOpacity;
        invOldOpacity = -1;
    }
    itemNoUse (1);
}
window.getItemToCount = (_ItemId) => {
    let count = 0;
    for (let arrayName in ItemsData) {
        if (arrayName !== "other" && arrayName !== "trade" && arrayName !== "with_trade" && arrayName !== "backpack") 
        {
            ItemsData[arrayName].forEach((i) => {
                if (i.ItemId == _ItemId) {
                    count += Math.round (i.Count);
                }
            })
        }
    }
    return count;
}
window.isItem = (_ItemsId) => {
    _ItemsId = JSON.parse (_ItemsId);
    let rItemId = [];
    for (let arrayName in ItemsData) {
        if (arrayName !== "other" && arrayName !== "trade" && arrayName !== "with_trade" && arrayName !== "backpack") 
        {
            ItemsData[arrayName].forEach((i) => {
                if (_ItemsId.includes(i.ItemId)) {
                    rItemId.push(i.ItemId);
                }
            })
        }
    }
    if (rItemId.length > 0) {
        executeClient ("client.inventory.GetItem", JSON.stringify(rItemId), true);
        return true;
    } else {
        executeClient ("client.inventory.GetItem", _ItemsId, false);
        return false;
    }
}
const Bool = (text) => {
    return String(text).toLowerCase() === "true";
}

//Выгрука

const InitData = (json, use = true) => {
    let itemsArray = JSON.parse(json);
    for (let arrayName in itemsArray) {
        const result = LoadData(maxSlots[arrayName], itemsArray[arrayName], use);
        ItemsData[arrayName] = result.items;
        
        // ✅ ОБНОВЛЯЕМ ВЕС ИНВЕНТАРЯ
        if (arrayName === "inventory") {
            inventoryWeight = result.weight;
        }
        // ✅ ДОБАВЛЯЕМ ОБНОВЛЕНИЕ ВЕСА РЮКЗАКА
        if (arrayName === "backpack") {
            backpackWeight = result.weight;
        }
    }
    
    // ✅ ДОБАВЛЯЕМ: Если данные из charData отличаются - используем их
    if ($charData) {
        if ($charData.InventoryWeight !== undefined && $charData.InventoryWeight !== inventoryWeight) {
            inventoryWeight = $charData.InventoryWeight;
        }
        if ($charData.BackpackWeight !== undefined && $charData.BackpackWeight !== backpackWeight) {
            backpackWeight = $charData.BackpackWeight;
        }
        if ($charData.MaxInventoryWeight !== undefined) {
            maxInventoryWeight = $charData.MaxInventoryWeight;
        }
        if ($charData.MaxBackpackWeight !== undefined) {
            maxBackpackWeight = $charData.MaxBackpackWeight;
        }
    }
}

let maxSlotBackpack = 30;
const InitMyData = (maxSlot, json, use = true) => {
    maxSlotBackpack = maxSlot;
    const result = LoadData(maxSlot, JSON.parse(json), use);
    ItemsData["backpack"] = result.items;
    
    // ✅ ОБНОВЛЯЕМ ВЕС РЮКЗАКА
    backpackWeight = result.weight;
    
    // ✅ ДОБАВЛЯЕМ: Синхронизация с charData
    if ($charData && $charData.BackpackWeight !== undefined) {
        backpackWeight = $charData.BackpackWeight;
    }
    if ($charData && $charData.MaxBackpackWeight !== undefined) {
        maxBackpackWeight = $charData.MaxBackpackWeight;
    }
}

const UpdateSpecialVars = (isInVehicle_info = false) => {
    isInVehicle = isInVehicle_info;
}

const LoadData = (maxSlot, json, use = true) => {
    let returnArray = [];
    let itemsIndex = 0;
    let itemsArray = json;
    let totalWeight = 0;
    
    // ✅ 1. Создаём пустой массив
    Array(maxSlot).fill(0).forEach((_, index) => {
        returnArray[index] = { ...clearSlot, use: use };
    });

    // ✅ 2. Размещаем предметы И создаём заглушки
    itemsArray.forEach((item) => {
        if (!item || item.ItemId === 0) return;
        
        const itemConfig = itemsInfo[item.ItemId] || {};
        const itemWidth = item.isTurn ? (itemConfig.Height || 1) : (itemConfig.Width || 1);
        const itemHeight = item.isTurn ? (itemConfig.Width || 1) : (itemConfig.Height || 1);
        
        const startX = item.Index % 6;
        const startY = Math.floor(item.Index / 6);
        
        // ✅ Размещаем предмет
        returnArray[item.Index] = {
            ...clearSlot,
            ...item,
            use: use,
        };
        
        // ✅ СОЗДАЁМ ЗАГЛУШКИ
        for (let dy = 0; dy < itemHeight; dy++) {
            for (let dx = 0; dx < itemWidth; dx++) {
                if (dx === 0 && dy === 0) continue; // Пропускаем главную клетку
                
                const placeholderIndex = (startY + dy) * 6 + (startX + dx);
                if (placeholderIndex < maxSlot) {
                    returnArray[placeholderIndex] = {
                        ...clearSlot,
                        Data: `placeholder_${item.Index}`,
                        use: false
                    };
                }
            }
        }
        
        // ✅ Подсчёт веса
        if (!item.Data?.startsWith("placeholder_")) {
            const itemWeightGrams = itemConfig.Weight || 0;
            const count = item.Count || 1;
            totalWeight += (itemWeightGrams / 1000) * count;
        }
    });
    
    return { items: returnArray, weight: totalWeight };
}

const InitSlotToPrice = (json = "[]") => {
    SlotToPrice = JSON.parse(json);
}

const InitOtherData = (otherId, otherName, json, maxSlot = 20, selectItemId = 0, isArmyCar_info = false, _isMyTent = false, _SlotToPrice = "[]", maxWeight = undefined) => {
    // ✅ ИСПРАВЛЕНО: Универсальная корректировка сигнатуры
    if (typeof maxWeight === 'undefined' && (typeof _SlotToPrice === 'number' || (!isNaN(Number(_SlotToPrice)) && String(_SlotToPrice).length < 7))) {
        maxWeight = Number(_SlotToPrice);
        _SlotToPrice = "[]";
    }

    maxWeight = Number(maxWeight) || 40000; // ✅ ДЕФОЛТ: 40 КГ (40000 ГРАММ)

    // ✅ КОНВЕРТИРУЕМ ГРАММЫ В КГ
    trunkMaxWeight = maxWeight / 1000; // ✅ ДОБАВЛЕНО: Делим на 1000!

    if (otherId == otherType.None) {
        if (OtherInfo.Id == otherType.None) return;
        closeOther();
        return;
    }
    
    OtherInfo.Id = otherId;
    OtherInfo.Name = otherName;
    OtherInfo.IsMyTent = _isMyTent;
    
    if (selectItemId != 0 && selectItemId.split("_").length) {
        OtherItemId = selectItemId.split("_")[0];
        OtherSqlId = selectItemId.split("_")[1];
    }

    console.log('[CEF DEBUG] Parsing JSON:', json);
    let itemsArray = JSON.parse(json);
    console.log('[CEF DEBUG] Parsed items:', itemsArray);
    
    let returnArray = Array(maxSlot).fill(null).map(() => ({ ...clearSlot }));
    const usedSlots = new Set();

    SlotToPrice = JSON.parse(_SlotToPrice);

    itemsArray.forEach((item) => {
        if (!item || !item.ItemId || item.ItemId === 0) return;
        
        if (item.Data?.startsWith("placeholder_")) {
            const index = item.Index;
            if (index >= 0 && index < maxSlot) {
                returnArray[index] = {
                    ...clearSlot,
                    Data: item.Data
                };
                usedSlots.add(index);
            }
            return;
        }
        
        const index = item.Index;
        console.log(`[CEF DEBUG] Placing ItemId=${item.ItemId} at Index=${index}`);
        
        if (index >= 0 && index < maxSlot) {
            const itemConfig = itemsInfo[item.ItemId] || {};
            const itemWidth = item.isTurn ? (itemConfig.Height || 1) : (itemConfig.Width || 1);
            const itemHeight = item.isTurn ? (itemConfig.Width || 1) : (itemConfig.Height || 1);
            
            returnArray[index] = {
                ...clearSlot,
                ...item
            };
            
            const maxCols = 6;
            const startX = index % maxCols;
            const startY = Math.floor(index / maxCols);
            
            for (let dy = 0; dy < itemHeight; dy++) {
                for (let dx = 0; dx < itemWidth; dx++) {
                    const slotIndex = (startY + dy) * maxCols + (startX + dx);
                    if (slotIndex < maxSlot) {
                        usedSlots.add(slotIndex);
                    }
                }
            }
        }
    });

    console.log('[CEF DEBUG] Final returnArray:', returnArray.filter(i => i.ItemId && i.ItemId !== 0));
    console.log('[CEF DEBUG] Used slots:', Array.from(usedSlots));
    console.log('[CEF DEBUG] trunkMaxWeight (КГ):', trunkMaxWeight); // ✅ ДОБАВЛЕНО

    ItemsData.other = returnArray;
    isArmyCar = isArmyCar_info;
}

const InitTradeData = (Name) => {
    tradeInfo.Active = true;

    tradeInfo.YourStatus = false;
    tradeInfo.YourStatusChange = false;
    ItemsData.trade = Array(maxSlots ["trade"]).fill(clearSlot);
    tradeInfo.YourMoney = "";

    tradeInfo.WithStatus = false;
    tradeInfo.WithStatusChange = false;
    tradeInfo.WithName = Name;
    tradeInfo.WithMoney = "";
    
    ItemsData.with_trade = Array(maxSlots ["with_trade"]).fill(clearSlot);
}

const UpdateSlot = (inventoryType, inventoryIndex, json, isInfo) => {
    const item = JSON.parse(json);
    
    if (isInfo && (inventoryType === "inventory" || inventoryType === "backpack")) {
        if (window.hudItem && typeof window.hudItem.drop === 'function') {
            window.hudItem.drop(item.ItemId, item.Count, item.Data, true);
        }
    }

    window.events.callEvent("cef.events.UpdateSlot", json);
    
    const oldItem = ItemsData[inventoryType][inventoryIndex];

    ItemsData[inventoryType][inventoryIndex] = {
        ...oldItem,
        ...item
    }
    
    // ✅ ПЕРЕСОЗДАЁМ МАТРИЦУ ПОСЛЕ ОБНОВЛЕНИЯ ОТ СЕРВЕРА
    if (inventoryType === "inventory" || inventoryType === "backpack" || inventoryType === "other") {
        rebuildMatrixAtomic(inventoryType);
    }
    
    let hoverIndex = -1,
        hoverArrayName = -1;
        
    if (hoverItem !== defaulHoverItem) {
        hoverIndex = hoverItem.index;
        hoverArrayName = hoverItem.arrayName;
    }
    
    if (hoverIndex === -1 && hoverArrayName === -1) {
        infoItem = defaulHoverItem;
    } else {            
        const _Item = getItemToIndex(hoverIndex, hoverArrayName);
        if (_Item.ItemId != 0) {
            infoItem = {
                ..._Item,
                index: hoverIndex,
                arrayName: hoverArrayName
            };
        } else {
            infoItem = defaulHoverItem;
        }
    }
    
    recalculateWeight(inventoryType);
}
function recalculateWeight(arrayName) {
    let totalWeight = 0;
    
    ItemsData[arrayName].forEach((item) => {
        if (item && item.ItemId && item.ItemId !== 0) {
            const itemConfig = itemsInfo[item.ItemId] || {};
            const itemWeightGrams = itemConfig.Weight || 0; // Вес в граммах
            const count = item.Count || 1;
            
            // ✅ КОНВЕРТИРУЕМ В КИЛОГРАММЫ
            totalWeight += (itemWeightGrams / 1000) * count;
        }
    });
    
    if (arrayName === "inventory") {
        inventoryWeight = totalWeight;
    } else if (arrayName === "backpack") {
        backpackWeight = totalWeight;
    }
}
window.getItem = (item) => {
    if (itemsInfo [item]) {
        return itemsInfo [item];
    }
    return {
        Name: "",
        icon: "",
        Type: "",
        Text: "",
        functionType: 0,
    }
}

const FastSlots = (json) => {
    fastSlots = JSON.parse(json);
}
onMount(() => {
if ($charData) {
        maxInventoryWeight = $charData.MaxInventoryWeight || 40;
        maxBackpackWeight = $charData.MaxBackpackWeight || 25;
    }
// ✅ ОБРАБОТЧИК setActiveWeapon (СОХРАНЯЕМ В accessories)
window.events.addEvent("cef.inventory.setActiveWeapon", (sqlId, itemId, data, index) => {
    console.log('[CEF] setActiveWeapon called:', { sqlId, itemId, data, index });
    
    const weaponSlotIndex = 19;
    
    ItemsData["accessories"][weaponSlotIndex] = {
        SqlId: sqlId,
        ItemId: itemId,
        Data: data,
        Count: 1,
        Index: index, // ✅ СОХРАНЯЕМ Index!
        isTurn: false,
        use: true
    };
    
    activeWeapon = ItemsData["accessories"][weaponSlotIndex];
    
    console.log('[CEF] activeWeapon set in accessories[19]:', activeWeapon);
});

// ✅ ОБРАБОТЧИК clearActiveWeapon
window.events.addEvent("cef.inventory.clearActiveWeapon", () => {
    console.log('[CEF] clearActiveWeapon called');
    
    const weaponSlotIndex = 19;
    ItemsData["accessories"][weaponSlotIndex] = { ...clearSlot };
    activeWeapon = null;
});
     window.events.addEvent("cef.inventory.UpdateActiveWeapon", updateActiveWeapon);

    // Инициализация инвентаря игрока
    window.events.addEvent("cef.inventory.InitData", InitData);

    window.events.addEvent("cef.inventory.InitMyData", InitMyData);

    window.events.addEvent("cef.inventory.UpdateSpecialVars", UpdateSpecialVars);
    
    // Инициализация инвентаря при взаимодействии с чем то
    window.events.addEvent("cef.inventory.InitOtherData", InitOtherData);
    
     window.events.addEvent("cef.inventory.UpdateWeight", (invWeight, bpWeight) => {
        console.log(`[CEF] UpdateWeight received: Inventory=${invWeight}, Backpack=${bpWeight}`);
        
        // ✅ ОБНОВЛЯЕМ ВЕС
        inventoryWeight = parseFloat(invWeight) || 0;
        backpackWeight = parseFloat(bpWeight) || 0;
        
        console.log(`[CEF] Updated: inventoryWeight=${inventoryWeight}, backpackWeight=${backpackWeight}`);
    });
    // Инициализация инвентаря при трейде
    window.events.addEvent("cef.inventory.InitTradeData", InitTradeData);

    // Обновление слота в любом ивентаре
    window.events.addEvent("cef.inventory.UpdateSlot", UpdateSlot);

    // Инициализация инвентаря игрока
    window.events.addEvent("cef.inventory.TradeUpdate", TradeUpdate);
    
    // Инициализация инвентаря игрока
    window.events.addEvent("cef.inventory.tradeMoney", handleInputChange);
    
    // Обновление информации о бучтрых слотах
    window.events.addEvent("cef.inventory.fastSlots", FastSlots);

    // Закрытие инвентаря
    window.events.addEvent("cef.inventory.Close", Close);

    window.events.addEvent("cef.inventory.SlotToPrice", InitSlotToPrice);
    // ✅ УСТАНАВЛИВАЕМ ДЕФОЛТЫ
    maxInventoryWeight = 40;
    maxBackpackWeight = 25;

    window.events.addEvent('cef.hp.Open', open);
    window.events.addEvent('cef.hp.Close', close);
    window.events.addEvent('cef.hp.UpdateHealth', updateHealth);
    window.events.addEvent('cef.eatwater.Open', open);
    window.events.addEvent('cef.eatwater.Close', close);
    window.events.addEvent('cef.eatwater.UpdateEat', updateEat);
    window.events.addEvent('cef.eatwater.UpdateWater', updateWater);

    window.mp.trigger("cefEatWaterReady");
    window.mp.trigger("cefReady");
    setTimeout(() => {
            const slot = document.querySelector('.slot');
            if (slot) {
                slotSize = slot.getBoundingClientRect().width;
            }
        }, 100);
});
$: if ($charData) {
    if ($charData.MaxInventoryWeight !== undefined) {
        maxInventoryWeight = $charData.MaxInventoryWeight;
    }
    if ($charData.MaxBackpackWeight !== undefined) {
        maxBackpackWeight = $charData.MaxBackpackWeight;
    }
}
import { onDestroy } from 'svelte'
onDestroy(() => {
     window.events.removeEvent("cef.inventory.setActiveWeapon");
    window.events.removeEvent("cef.inventory.clearActiveWeapon");
    window.events.removeEvent("cef.inventory.UpdateActiveWeapon", updateActiveWeapon);
    window.events.removeEvent("client.inventory.InitActiveWeapon");

    // Инициализация инвентаря игрока
    window.events.removeEvent("cef.inventory.InitData", InitData);
    
    window.events.removeEvent("cef.inventory.InitMyData", InitMyData);

    window.events.removeEvent("cef.inventory.UpdateSpecialVars", UpdateSpecialVars);
    
    // Инициализация инвентаря при взаимодействии с чем то
    window.events.removeEvent("cef.inventory.InitOtherData", InitOtherData);
    
    // Инициализация инвентаря при трейде
    window.events.removeEvent("cef.inventory.InitTradeData", InitTradeData);

    // Обновление слота в любом ивентаре
    window.events.removeEvent("cef.inventory.UpdateSlot", UpdateSlot);

    // Обновление информации о items
    window.events.removeEvent("cef.inventory.Init", Init);

    // Инициализация инвентаря игрока
    window.events.removeEvent("cef.inventory.TradeUpdate", TradeUpdate);
    
    // Инициализация инвентаря игрока
    window.events.removeEvent("cef.inventory.tradeMoney", handleInputChange);
    
    // Обновление информации о бучтрых слотах
    window.events.removeEvent("cef.inventory.fastSlots", FastSlots);

    // Закрытие инвентаря
    window.events.removeEvent("cef.inventory.Close", Close);

    window.events.removeEvent("cef.inventory.SlotToPrice", InitSlotToPrice);

    
});

const onKeyDown = (event) => {
        if (!visible) return;
        
        // CTRL (прозрачность)
        if (event.which === 17 && invOldOpacity === -1) {
            invOldOpacity = invOpacity;
            invOpacity = 0;
        }
        
        // ✅ ПРОБЕЛ (ПОВОРОТ ПРЕДМЕТА)
        if (event.which === 32 && isDragging && selectItem.ItemId) {
            event.preventDefault();
            event.stopPropagation();
            
            const itemConfig = itemsInfo[selectItem.ItemId] || {};
            const width = itemConfig.Width || 1;
            const height = itemConfig.Height || 1;
            
            // Если предмет квадратный (1x1, 2x2 и т.д.) - не поворачиваем
            if (width === height) return;
            
            // ✅ ПЕРЕКЛЮЧАЕМ ПОВОРОТ (РЕАКТИВНОСТЬ!)
            selectItem = {
                ...selectItem,
                isTurn: !selectItem.isTurn
            };
            
            // ✅ МЕНЯЕМ МЕСТАМИ РАЗМЕРЫ HANDLER
            const oldWidth = handler.width;
            const oldHeight = handler.height;
            handler = {
                ...handler,
                width: oldHeight,
                height: oldWidth,
                offsetX: oldHeight / 2,
                offsetY: oldWidth / 2
            };
            
            // ✅ ОБНОВЛЯЕМ КООРДИНАТЫ ЧТОБЫ ПРЕДМЕТ НЕ "ПРЫГАЛ"
            coords.update(c => ({
                x: c.x,
                y: c.y
            }));
        }
    }

    const onKeyUp = (event) => {  
        if (!visible) return;
        
        // CTRL (возврат прозрачности)
        if (event.which === 17 && invOldOpacity != -1) {
            invOpacity = invOldOpacity;
            invOldOpacity = -1;
        }
    }
    // ✅ ПРОВЕРКА: Можно ли разместить предмет в указанной позиции
// ✅ НОВАЯ ВЕРСИЯ checkCanPlaceItem
// ✅ НОВАЯ ВЕРСИЯ: Проверяет ВСЮ ОБЛАСТЬ для многоклеточного предмета
function checkCanPlaceItem(targetIndex, targetArrayName, itemWidth, itemHeight, sourceIndex, sourceArrayName) {
    if (!targetArrayName || !sourceArrayName || targetIndex === undefined || sourceIndex === undefined) {
        return false;
    }
    
    const matrix = createMatrix(targetArrayName);
    
    let maxCols = 6;
    let maxRows = matrix.length;
    
    const startX = targetIndex % maxCols;
    const startY = Math.floor(targetIndex / maxCols);
    
    // Проверка выхода за границы
    if (startX + itemWidth > maxCols || startY + itemHeight > maxRows) {
        return false;
    }
    
    const sourceItem = ItemsData[sourceArrayName]?.[sourceIndex];
    
    // Проверяем ВСЕ клетки, которые займёт предмет
    for (let y = 0; y < itemHeight; y++) {
        for (let x = 0; x < itemWidth; x++) {
            const checkY = startY + y;
            const checkX = startX + x;
            
            if (checkY >= maxRows || checkX >= maxCols) {
                return false;
            }
            
            const cellItem = matrix[checkY]?.[checkX];
            
            // Клетка занята ДРУГИМ предметом
            if (cellItem && cellItem.SqlId && cellItem.SqlId !== sourceItem?.SqlId) {
                return false;
            }
        }
    }
    
    return true;
}
// Слот
const handleSlotMouseEnter = (event, index, arrayName) => {
    if (selectItem.use === stageItem.move && hoverItem === defaulHoverItem) {
        hoverItem = {
            index: index,
            arrayName: arrayName
        };
    }
    
    // ✅ ПРОВЕРКА НА СУЩЕСТВОВАНИЕ ПРЕДМЕТА
    if (selectItem.use === stageItem.move && selectItem && selectItem.ItemId && selectItem.ItemId !== 0) {
        const slot = event.currentTarget;
        if (!slot) return;
        
        const highlight = slot.querySelector('.highlight');
        if (!highlight) return;
        
        const itemConfig = itemsInfo[selectItem.ItemId];
        if (!itemConfig) return;
        
        // ✅ УЧИТЫВАЕМ ПОВОРОТ
        const itemWidth = selectItem.isTurn ? (itemConfig.Height || 1) : (itemConfig.Width || 1);
        const itemHeight = selectItem.isTurn ? (itemConfig.Width || 1) : (itemConfig.Height || 1);
        
        const slotRect = slot.getBoundingClientRect();
        const slotSize = slotRect.width;
        
        const highlightWidth = slotSize * itemWidth;
        const highlightHeight = slotSize * itemHeight;
        
        // ✅ ПРОВЕРЯЕМ ВСЮ ОБЛАСТЬ (А НЕ 1 КЛЕТКУ!)
    const canPlace = checkCanPlaceItem(index, arrayName, itemWidth, itemHeight, selectItem.index, selectItem.arrayName);
        
        if (canPlace) {
            highlight.style.backgroundColor = "rgba(105, 240, 108, 0.3)"; // Зелёный
        } else {
            highlight.style.backgroundColor = "rgba(247, 20, 43, 0.3)"; // Красный
        }
        
        highlight.style.width = `${slotSize * itemWidth}px`;
        highlight.style.height = `${slotSize * itemHeight}px`;
    }
    
    // Инфо о предмете
    const targetItem = getItemToIndex(index, arrayName);
    if (selectItem.use !== stageItem.useItem && 
        selectItem.use !== stageItem.move && 
        targetItem && targetItem.ItemId && targetItem.ItemId !== 0) {
        
        const target = event.target.getBoundingClientRect();
        coords.set({ x: (target.x + target.width/2), y: target.y });
        infoItem = {
            ...targetItem,
            index: index,
            arrayName: arrayName
        };
    }
}
    

// Когда выходим из зоны ячейки
const handleSlotMouseLeave = (event) => {
    // Сброс highlight
    const slot = event.currentTarget;
    const highlight = slot.querySelector('.highlight');
    if (highlight) {
        highlight.style.backgroundColor = "";
        highlight.style.width = "0";
        highlight.style.height = "0";
    }
    
    if (hoverItem !== defaulHoverItem) hoverItem = defaulHoverItem;
    if (infoItem !== defaulHoverItem) infoItem = defaulHoverItem;
    if (mouseLeaveSelectedItem === false) mouseLeaveSelectedItem = true;
}
//

const closeOther = () => {
    OtherInfo.Id = otherType.None;
    OtherItemId = 0;
    OtherSqlId = 0;
    OtherInfo.Name = "";
    ItemsData.other = Array(maxSlots.other).fill(clearSlot);
    executeClient ("client.inventory.OtherClose");
}

const handleSlotMouseUp = () => {
    if (selectItem.use === stageItem.info && clickTime >= new Date().getTime()) {
        const index = selectItem.index;
        const arrayName = selectItem.arrayName;
        const _sItem = getItemToIndex (index, arrayName);
        const _sInfoItem = window.getItem (_sItem.ItemId);

        if (selectItem.arrayName === "other" || selectItem.arrayName === "backpack") {
    let MaxStakcItems = 0;
    
    // ✅ ПЕРЕДАЁМ selectItem.arrayName И selectItem.index
    if ((MaxStakcItems = getMaxStakcItems(_sItem, _sInfoItem, selectItem.arrayName, selectItem.index)) == -1) {
        itemNoUse(2);
        return;
    }
    
    if (MaxStakcItems > 0) 
        executeClient("client.gamemenu.inventory.stack", arrayName, index, 2, MaxStakcItems);
    else 
        executeClient("client.gamemenu.inventory.stack", arrayName, index, 2, _sItem.Count);

        } else if (_sInfoItem.functionType === ItemType.Cases && itemIdCaseToId [Number (_sItem.ItemId)] !== undefined) {
            window.router.setPopUp("PopupRoulette", itemIdCaseToId [Number (_sItem.ItemId)]);
        } else if (OtherSqlId && Number (OtherSqlId) === Number (_sItem.SqlId)) {
            closeOther ();
            executeClient ("client.gamemenu.inventory.use", arrayName, index);                
        } else executeClient ("client.gamemenu.inventory.use", arrayName, index);
        itemNoUse (3);
    }
    else if (selectItem.use === stageItem.get || selectItem.use === stageItem.info) {
        //if (getItemsUse (selectItem) !== false && (arrayName === "accessories" || arrayName === "inventory" || arrayName === "backpack" || arrayName === "other" || arrayName === "other")) {
            const index = selectItem.index;

            const arrayName = selectItem.arrayName;

            if (updateItem(index, arrayName, "hover")) {
                selectItem = {
                    ...getItemToIndex(index, arrayName),
                    use: stageItem.info,
                    index: index,
                    arrayName: arrayName
                }
            } else selectItem = defaulSelectItem;
        //} else itemNoUse (4);
    }
}

const setAccessories = () => {
    if (selectItem === defaulSelectItem) return;
    else if (hoverItem === defaulHoverItem && selectItem.use === stageItem.move && selectItem.arrayName !== "accessories") {
        const selectIndex = selectItem.index;
        const selectArrayName = selectItem.arrayName;
        const _sItem = getItemToIndex (selectIndex, selectArrayName);
        const _sInfoItem = window.getItem (_sItem.ItemId);
        if (selectArrayName !== "inventory") {
            itemNoUse (5);
            window.notificationAdd(4, 9, translateText('player1', 'Сначала переложите предмет в собственный инвентарь!'), 3000);
            return;
        }
        
        let hoverIndex = setClothes (_sItem.ItemId);

        if (hoverIndex == -2) return itemNoUse (6);

        hoverIndex = hoverIndex.slotId;
        const hoverArrayName = "accessories";

        const _hItem = getItemToIndex (hoverIndex, hoverArrayName);

        const _hInfoItem = window.getItem (_hItem.ItemId);

        if (isMove (hoverIndex, hoverArrayName, _sItem, _sInfoItem) == -2) {
            itemNoUse (7);
            return;
        }

        executeClient ("client.gamemenu.inventory.move", selectArrayName, selectIndex, hoverArrayName, hoverIndex);

        //{"Name":"Маска","Description":"","Icon":"item-pizza","Type":"Одежда","Model":3887136870,"Stack":1,"functionType":1}
        if (_hItem.ItemId === _sItem.ItemId && Number (_hInfoItem.Stack) > 1) {
            const amount = (_hItem.Count === undefined || _hItem.Count < 2 || !isNumber(_hItem.Count)) ? 1 : _hItem.Count;

            if (Number (_hInfoItem.Stack) >= (amount + _sItem.Count)) {
                _sItem.Count += amount;
                setItem (hoverIndex, hoverArrayName, _sItem);
                setItem (selectIndex, selectArrayName, clearSlot);

            } else {
                _hItem.Count = (amount + _sItem.Count) - _hInfoItem.Stack;
                _sItem.Count = _hInfoItem.Stack;
                setItem (hoverIndex, hoverArrayName, _sItem);
                setItem (selectIndex, selectArrayName, _hItem);
            }
        } else {
            setItem (hoverIndex, hoverArrayName, _sItem);
            setItem (selectIndex, selectArrayName, _hItem);
        }
        itemNoUse (8);
    }
}

const UpdateClothes = (event, componentId, drawableId, textureId) => {
    
    executeClient (event, componentId, drawableId, textureId);
}

const handleMouseDown = (event, index, arrayName) => {
    if (event.which == 1) {
        executeClient("sounds.playInterface", "inventory/keys", 0.005);
        
        const item = getItemToIndex(index, arrayName);

        // ✅ ПРОВЕРКА НА СУЩЕСТВОВАНИЕ ПРЕДМЕТА
        if (!item || !item.ItemId || item.ItemId === 0) return;

        if (((selectItem.use === stageItem.info && 
             (selectItem.index !== index || selectItem.arrayName !== arrayName)) ||
             selectItem.use !== stageItem.info) && 
             item.use) {

            if (arrayName === "other" && OtherInfo.Id === otherType.Nearby) {
                if (OtherInfo.Id === otherType.Nearby && item.remoteId) 
                    return executeClient ("client.gamemenu.inventory.nearby", item.remoteId);
            } else if (arrayName === "other" && OtherInfo.Id === otherType.Tent) {
                   let _infoItem = window.getItem (item.ItemId);

                    const _selectItem = {
                        ...item,
                        use: stageItem.useItem,
                        index: index,
                        arrayName: arrayName,
                        tent: true,
                        info: _infoItem
                    }

                    unHoverAll ();
                    updateItem(index, arrayName, "hover", true);
                    infoItem = defaulHoverItem;
                    
                    coords.set({ x: event.clientX, y: event.clientY });
                    clickTime = new Date().getTime() + 200;
                    StackValue = 1;
                    selectItem = _selectItem;
                    
                    if (item.Count > 1) {
                        rangeslidercreate (item.Count);
                    }

                    return;
                }
                
                if (OtherSqlId && Number (OtherSqlId) === Number (getItemToIndex(index, arrayName).SqlId)) {
                    closeOther ();
                }

                itemNoUse(9);

                const target = event.target.getBoundingClientRect();
                const offsetInElementX = (target.width - (target.right - event.clientX));
                const offsetInElementY = (target.height - (target.bottom - event.clientY));

                coords.set({ x: event.clientX, y: event.clientY });
                clickTime = new Date().getTime() + 1000;
                
                isDragging = true;
                selectItem = {
                    ...getItemToIndex(index, arrayName),
                    use: stageItem.get,
                    width: target.width,
                    height: target.height,
                    offsetInElementX: offsetInElementX,
                    offsetInElementY: offsetInElementY,
                    clientX: event.clientX,
                    clientY: event.clientY,
                    index: index,
                    arrayName: arrayName,
                }

               

                mouseLeaveSelectedItem = false;
                
               
            }
            
        } else if (event.which == 3 && (arrayName !== "other" || (arrayName === "other" && OtherInfo.Id !== otherType.Nearby && OtherInfo.Id !== otherType.Tent)) && ItemsData[arrayName][index].ItemId != 0 && getItemToIndex(index, arrayName).use) {
            const item = getItemToIndex(index, arrayName);

            const _selectItem = {
                ...item,
                use: stageItem.useItem,
                index: index,
                arrayName: arrayName
            }
            
            if (getItemsUse (selectItem) === false && OtherInfo.Id <= otherType.None && item.Count <= 0 && getDropItem (arrayName, item.ItemId) === false) return;

            unHoverAll ();
            updateItem(index, arrayName, "hover", true);
            infoItem = defaulHoverItem;
            
            coords.set({ x: event.clientX, y: event.clientY });
            selectItem = _selectItem;
        }
    }
function getPositionId(arrayName) {
        const positions = {
            'inventory': '1',
            'other': '7',
            'backpack': '18',
            'accessories': '9',
            'fastSlots': '20'
        };
        return positions[arrayName] || '1';
    }
const handleInputChange = (name, value) => {
    value = Math.round(value.replace(/\D+/g, ""));
    if (value < 0) value = 0;
    else if (value > 9999999) value = 9999999;
    tradeInfo[name] = value;
    
    if (name === "YourMoney") executeClient ("client.gamemenu.inventory.tradeMoney", value);
}

const onBlur = () => {
    if (tradeInfo.YourMoney < 0) {
        window.notificationAdd(4, 9, translateText('player1', 'Сумма не может быть меньше 0.'), 3000);
        tradeInfo.YourMoney = 0;
        //return;
    } else if (tradeInfo.YourMoney > 9999999) {
        window.notificationAdd(4, 9, translateText('player1', 'Сумма не может быть больше $9.999.999.'), 3000);
        tradeInfo.YourMoney = 9999999;
        //return;
    } else if (Number($charMoney) < tradeInfo.YourMoney) {
        tradeInfo.YourMoney = Number($charMoney);
        window.notificationAdd(4, 9, `${translateText('player1', 'Сумма не может быть больше')} ${format("money", tradeInfo.YourMoney)}.`, 3000);
        //return;
    }
    executeClient ("client.gamemenu.inventory.tradeMoney", Math.round(tradeInfo.YourMoney));
}

//Глобальные
const handleGlobalMouseMove = (event) => {
    if (!visible) return;
    else if (isMoveBlock) {
        moveBlock[isMoveBlock] = [
            event.clientY - selectItem.offsetInElementY,
            event.clientX - selectItem.offsetInElementX
        ]
        
        if (moveBlock[isMoveBlock][0] + selectItem.height > window.innerHeight) moveBlock[isMoveBlock][0] = window.innerHeight - selectItem.height;
        else if (moveBlock[isMoveBlock][0] < 0) moveBlock[isMoveBlock][0] = 0;

        if (moveBlock[isMoveBlock][1] + selectItem.width > window.innerWidth) moveBlock[isMoveBlock][1] = window.innerWidth - selectItem.width;
        else if (moveBlock[isMoveBlock][1] < 0) moveBlock[isMoveBlock][1] = 0;
    }
    else if (infoItem !== defaulHoverItem) {
        boxInfoLeft = fixOutToCenter ($coords.x, boxItemInfo);
        boxInfoTop = fixOutToTop ($coords.y, boxItemInfo);
    }
    else if ((selectItem.use === stageItem.move && infoItem === defaulHoverItem) || (selectItem.use !== stageItem.useItem && selectItem.use !== stageItem.get && infoItem === defaulHoverItem)) {
        let clientX = event.clientX;
        let clientY = event.clientY;
        
        if (clientY + selectItem.height > window.innerHeight) clientY = window.innerHeight - selectItem.height;
        else if (clientY < 0) clientY = 0;

        if (clientX + selectItem.width > window.innerWidth) clientX = window.innerWidth - selectItem.width;
        else if (clientX < 0) clientX = 0;
        
        coords.set({ x: clientX, y: clientY });

    } else if (selectItem.use === stageItem.get && (selectItem.clientX !== event.clientX || selectItem.clientY !== event.clientY)) {
        unHoverAll ();
        selectItem = {
            ...selectItem,
            use: stageItem.move,
        }
        let clientX = event.clientX;
        let clientY = event.clientY;
        
        if (clientY + selectItem.height > window.innerHeight) clientY = window.innerHeight - selectItem.height;
        else if (clientY < 0) clientY = 0;

        if (clientX + selectItem.width > window.innerWidth) clientX = window.innerWidth - selectItem.width;
        else if (clientX < 0) clientX = 0;

        coords.set({ x: clientX, y: clientY });            
    }
}

const onUseItem = () => {
    if (selectItem.use === stageItem.useItem) {
        const selectIndex = selectItem.index;
        const selectArrayName = selectItem.arrayName;

        const Item = getItemToIndex(selectIndex, selectArrayName);
        const InfoItem = window.getItem (Item.ItemId);

        if (InfoItem.functionType === ItemType.Cases && itemIdCaseToId [Number (Item.ItemId)] !== undefined) {
            window.router.setPopUp("PopupRoulette", itemIdCaseToId [Number (Item.ItemId)] );
        } else if (OtherSqlId && Number (OtherSqlId) === Number (Item.SqlId)) {
            closeOther ();
        } else {
            executeClient ("client.gamemenu.inventory.use", selectArrayName, selectIndex);
        }
        itemNoUse (10);
    }
}

const onDropItem = () => {
    if (selectItem.use === stageItem.useItem) {
        const selectIndex = selectItem.index;
        const selectArrayName = selectItem.arrayName;

        if (selectItem.Count > 1) {
            ItemStack = 1;
            rangeslidercreate (selectItem.Count);
        } else {
            itemNoUse (11);
            executeClient ("client.gamemenu.inventory.drop", selectArrayName, selectIndex);
        }
    }
}
// ✅ ФУНКЦИЯ ПОИСКА ПЕРВОГО СВОБОДНОГО СЛОТА
function findFreeSlot(arrayName, item) {
    if (!ItemsData[arrayName]) return -1;
    
    const itemConfig = itemsInfo[item.ItemId] || {};
    const itemWidth = itemConfig.Width || 1;
    const itemHeight = itemConfig.Height || 1;
    
    const matrix = createMatrix(arrayName);
    const maxCols = 6;
    const maxRows = arrayName === "inventory" ? 17 : 
                    arrayName === "backpack" ? 8 : 19;
    
    // Ищем первую свободную позицию
    for (let y = 0; y < maxRows; y++) {
        for (let x = 0; x < maxCols; x++) {
            const startIndex = y * maxCols + x;
            
            // Проверяем, поместится ли предмет
            if (checkCanPlaceItem(startIndex, arrayName, itemWidth, itemHeight, -1, "accessories")) {
                return startIndex;
            }
        }
    }
    
    return -1; // Нет свободного места
}
const onTransfer = () => {
    if (selectItem.use === stageItem.useItem) {
        const selectIndex = selectItem.index;
        const selectArrayName = selectItem.arrayName;

        if (selectItem.Count > 1) {
            ItemStack = 2;
            rangeslidercreate(selectItem.Count);
        } else {
            const _sItem = getItemToIndex(selectIndex, selectArrayName);
            const _sInfoItem = window.getItem(_sItem.ItemId);
            
            if (selectItem.arrayName !== "other" && isMove(selectIndex, "other", _sItem, _sInfoItem) == -2) {
                itemNoUse(12);
                return;
            } 
            
            // ✅ ПЕРЕДАЁМ selectArrayName И selectIndex
            else if ((selectItem.arrayName === "other" || selectItem.arrayName === "backpack") && 
                     getMaxStakcItems(_sItem, _sInfoItem, selectArrayName, selectIndex) != 0) {
                itemNoUse(13);
                return;
            }
            
            executeClient("client.gamemenu.inventory.stack", selectArrayName, selectIndex, 2, 1);
            itemNoUse(14);
        }
    }
}

const handleInputStackChange = (value) => {
    value = Math.round(value.replace(/\D+/g, ""));
    if (value < 0) value = 0;
    else if (ItemStack === 0 && value > selectItem.Count - 1) value = selectItem.Count - 1;
    else if (ItemStack !== 0 && value > selectItem.Count) value = selectItem.Count;
    StackValue = value;
}

const onBlurStack = () => {
    if (StackValue < 1) StackValue = 1;
    else if (StackValue > selectItem.Count - 1) StackValue = selectItem.Count - 1;
}

const onStack = () => {
    if (selectItem.use === stageItem.useItem) {
        const selectIndex = selectItem.index;
        const selectArrayName = selectItem.arrayName;
        
        if (ItemStack == 2) {
            const _sItem = getItemToIndex(selectIndex, selectArrayName);
            const _sInfoItem = window.getItem(_sItem.ItemId);
            
            if (selectItem.arrayName !== "other" && isMove(selectIndex, "other", _sItem, _sInfoItem) == -2) {
                itemNoUse(15);
                return;
            }
            
            let MaxStakcItems = 0;
            
            // ✅ ПЕРЕДАЁМ selectArrayName И selectIndex
            if ((selectItem.arrayName === "other" || selectItem.arrayName === "backpack") && 
                (MaxStakcItems = getMaxStakcItems(_sItem, _sInfoItem, selectArrayName, selectIndex)) == -1) {
                itemNoUse(16);
                return;
            }
            
            if (MaxStakcItems > 0) StackValue = MaxStakcItems;
        }
        
        executeClient("client.gamemenu.inventory.stack", selectArrayName, selectIndex, ItemStack, StackValue);
        itemNoUse(17);
    }
}
const onBuy = () => {
    if (selectItem.use === stageItem.useItem) {
        const selectIndex = selectItem.index;
        const selectArrayName = selectItem.arrayName;
        executeClient ("client.gamemenu.inventory.buy", selectArrayName, selectIndex, StackValue);
        itemNoUse (17);
    }
}

const setClothes = (ItemId) => {
    if (ItemId === 12 || ItemId === 15) {
        return clothes["Bags"];
    } else if (ItemId === -15) {
        return clothes["Watches"];
    }
    let returnSlotId = -2;
    clothesId.forEach((item) => {
        if (clothes[item].itemId === ItemId) returnSlotId = clothes[item];
    });
    return returnSlotId;
}

const isMove = (index, arrayName, item, itemInfo) => {
    const OtherInfoId = OtherInfo.Id;
    let dataParse;
    if (item.ItemId != 0 && item.Data.split("_").length) dataParse = item.Data.split("_");

    if (arrayName === "accessories" && index === 8 && (getItemToIndex (8, "accessories").ItemId === 12 || getItemToIndex (8, "accessories").ItemId === 15))
    {
        window.notificationAdd(4, 9, translateText('player1', 'Это действие недоступно'), 3000);
        return -2;
    }
    else if (arrayName === "accessories" && item.ItemId != 0 && item.ItemId != -9 && item.ItemId != -5 && item.ItemId != -1 && itemInfo.functionType === ItemType.Clothes && dataParse && dataParse.length >= 2 && Bool(dataParse[2]) !== Bool($charGender)) {
        window.notificationAdd(4, 9, `Это ${Bool(dataParse[2]) ? translateText('player1', 'мужская') : translateText('player1', 'женская')} ${translateText('player1', 'одежда')}`, 3000);
        return -2;
    } else if (arrayName === "accessories" && item.ItemId != 0 && (clothes[clothesId[index]].itemId !== item.ItemId || (index === 8 && item.ItemId !== 12 && item.ItemId !== 15) || (index === 11 && item.ItemId !== -15))) {
        const _id = setClothes (item.ItemId);
        if (_id == -2) {
            window.notificationAdd(4, 9, translateText('player1', 'Данный слот не доступен!'), 3000);
            return -2;
        }
        //else if (_id.itemId == item.ItemId) return -2;
        return _id.slotId;
    } else if (arrayName === "accessories" && item.ItemId != 0 && index === 1 && !$charGender && (item.Data === "127_0_True" || item.Data === "127_2_True")) {
        window.notificationAdd(4, 9, translateText('player1', 'Вы не можете надеть этот уникальный аксессуар'), 3000);
        return -2;
    } else if (arrayName === "other" && OtherInfoId === otherType.Safe && item.ItemId != 0 && itemInfo.functionType !== ItemType.Weapons &&  itemInfo.functionType !== ItemType.MeleeWeapons) {//Оружейный сейф
        window.notificationAdd(4, 9, translateText('player1', 'В данный сейф можно положить только оружие'), 3000);
        return -2;
    } else if (arrayName === "other" && OtherInfoId === otherType.Chiffonier && item.ItemId != 0 && itemInfo.functionType !== ItemType.Clothes) {//Cейф под одежду
        window.notificationAdd(4, 9, translateText('player1', 'В данный шкаф можно положить только одежду'), 3000);
        return -2;
    } else if (arrayName === "other" && OtherInfoId === otherType.Wardrobe && item.ItemId != 0 && (item.ItemId == 109 || item.ItemId == 12 || item.ItemId == 15 || item.ItemId == 19 || item.ItemId == 40 || item.ItemId == 41 || itemInfo.functionType === ItemType.Clothes || itemInfo.functionType === ItemType.Weapons)) {
        window.notificationAdd(4, 9, translateText('player1', 'Эта вещь не предназначена для этого шкафа'), 3000);
        return -2;
    } else if (arrayName === "other" && OtherInfoId === otherType.Fraction && item.ItemId != 0 && itemInfo.functionType !== ItemType.Weapons && itemInfo.functionType !== ItemType.Ammo && item.ItemId != -9) {
        window.notificationAdd(4, 9, translateText('player1', 'На склад можно положить только оружие или патроны'), 3000);
        return -2;
    } else if ((arrayName === "inventory" || arrayName === "backpack") && OtherInfoId === otherType.Fraction && item.ItemId != 0) {
    let checkItem = getItemToIndex(index, arrayName);
    if (checkItem.ItemId != 0) {
        window.notificationAdd(4, 9, 'Переложить можно только в пустой слот', 3000);
        return -2;
    }

    // ✅ ПЕРЕДАЁМ arrayName И index
    if (getMaxStakcItems(item, itemInfo, arrayName, index) === -1) return -2;

        

        /*let success = true;
        let count = item.Count;
        ItemsData[arrayName].forEach((i) => {
            if (success && item.ItemId == i.ItemId && item.SqlId != i.SqlId) {
                count += i.Count;
                if (count > itemInfo.Stack) {
                    success = false;
                    window.notificationAdd(4, 9, translateText('player1', 'Недостаточно места для такого количества'), 3000);
                }
            }
        })*/

    } else if (arrayName === "other" && OtherInfoId === otherType.Organization && item.ItemId != 0 && itemInfo.functionType !== ItemType.Weapons &&  itemInfo.functionType !== ItemType.Ammo && item.ItemId != -9) {
        window.notificationAdd(4, 9, translateText('player1', 'На склад можно положить только оружие или патроны'), 3000);
        return -2;
    } else if (arrayName === "other" && OtherInfoId === otherType.Key && item.ItemId != 0 && item.ItemId != 19) {
        window.notificationAdd(4, 9, translateText('player1', 'Только ключи от т/c'), 3000);
        return -2;
    } else if (arrayName === "other" && OtherInfoId === otherType.Nearby) {
        window.notificationAdd(4, 9, translateText('player1', 'Данное действие недоступно!'), 3000);
        return -2;
    } else if (arrayName === "other" && OtherInfoId === otherType.Tent && !OtherInfo.IsMyTent) {
        window.notificationAdd(4, 9, translateText('player1', 'Данное действие недоступно!'), 3000);
        return -2; 
    } else if (arrayName === "other" && OtherInfoId === otherType.Tent && OtherInfo.IsMyTent && item.ItemId != 0 && (item.ItemId == 19)) {
        window.notificationAdd(4, 9, translateText('player1', 'Нельзя продавать этот предмет.'), 3000);
        return -2;
    } else if (OtherInfoId === otherType.Vehicle && isArmyCar === true && item.ItemId != 0 && (item.ItemId == 237 || item.ItemId == 238 || item.ItemId == 239 || item.ItemId == 240 || item.ItemId == 241 || item.ItemId == 242)) {
        window.notificationAdd(4, 9, translateText('player1', 'Нельзя перекладывать этот предмет.'), 3000);
        return -2;
    } else if ((arrayName === "inventory" || arrayName === "accessories") && item.ItemId == -9 && isInVehicle === true) {
        window.notificationAdd(4, 9, translateText('player1', 'Невозможно снять бронежилет находясь в транспорте.'), 3000);
        executeClient ("checkClientSpecialVars");
        return -2;
    } else if (arrayName === "other" && OtherInfoId === otherType.wComponents && item.ItemId != 0) {            
        const weaponHash = ItemToWeaponHash [OtherItemId];
        let success = 0;
        if (!(item.ItemId >= 206 && 217 >= item.ItemId)) {
            window.notificationAdd(4, 9, translateText('player1', 'Этот слот предназначен только для модификаций'), 3000);
            return -2;
        }
        else if (item.ItemId >= 206 && 217 >= item.ItemId) {
            if (Number (dataParse[0]) == Number (weaponHash)) {
                success = 1;
            }
            if (wComponents [weaponHash] && wComponents [weaponHash].Components) {
                let componentHash;
                let typeId = -1;
                //Сначала проверяем есть ли он в списке компонентов
                for (componentHash in wComponents [weaponHash].Components) {
                    if (Number (dataParse[1]) == Number (componentHash)) {
                        success = 1;
                        typeId = wComponents [weaponHash].Components [dataParse[1]].Type;
                    }
                }
                //Затем проверяемм есть ли уже такой тип 
                if (success == 1) {
                    ItemsData["other"].forEach((i) => {
                        if (success != -1 && i.ItemId != 0 && i.Data.split("_").length) {
                            let dParse = i.Data.split("_");                    
                            if (wComponents [weaponHash].Components [dParse[1]] && wComponents [weaponHash].Components [dParse[1]].Type == typeId) {
                                success = -1;
                            }
                        }
                    })
                }
            }
        }
        if (success == 1) return -1;
        else if (success == -1) window.notificationAdd(4, 9, translateText('player1', 'Модификация такого типа уже установлена на данномм оружие!'), 3000);
        else window.notificationAdd(4, 9, translateText('player1', 'Данная модификация не подходит к этому оружию!'), 3000);
        return -2;
    } else if (arrayName === "fastSlots" && index === 4 &&
            item.ItemId != 0 &&
            item.ItemId != -1) {
        window.notificationAdd(4, 9, translateText('player1', 'Этот слот предназначен только для масок'), 3000);
        return -2;
    } else if (arrayName === "fastSlots" && index !== 4 &&
                item.ItemId != 0 &&
                itemInfo.functionType !== ItemType.Weapons &&
                itemInfo.functionType !== ItemType.MeleeWeapons &&
                item.ItemId != 6 &&
                item.ItemId != 7 &&
                item.ItemId != 8 &&
                item.ItemId != 3 &&
                item.ItemId != 5 &&
                item.ItemId != 9 &&
                item.ItemId != 10 &&
                item.ItemId != 1 &&
                item.ItemId != 280 &&
                item.ItemId != 225 &&
                item.ItemId != 226 &&
                item.ItemId != 227 &&
                item.ItemId != 228 &&
                item.ItemId != 229 &&
                item.ItemId != 230 &&
                item.ItemId != 231 &&
                item.ItemId != 232 &&
                item.ItemId != 233 &&
                item.ItemId != 388 &&
                item.ItemId != 389 &&
                item.ItemId != ItemId.VehicleNumber) {
        window.notificationAdd(4, 9, `${translateText('player1', 'Вы не можете положить сюда')} ${itemInfo.Name}`, 3000);
        return -2;
    }/* else if (arrayName === "other" && !getMaxStakcItems (item, itemInfo)) {
        window.notificationAdd(4, 9, `Вы не можете больше вместить ${itemInfo.Name}`, 3000);
        return -2;
    }*/
    else if ((arrayName === "backpack" && (item.ItemId == -5 || item.ItemId == 12)) || (arrayName === "other" && ((item.ItemId === -5 && Number(item.Data.split("_")[0]) == 40) || item.ItemId == 12))) 
    {
        window.notificationAdd(4, 9, `${translateText('player1', 'Вы не можете положить сюда')} ${itemInfo.Name}`, 3000);
        return -2;
    }
    else if ((arrayName !== "backpack" && arrayName !== "other") && (item.ItemId == 13 || item.ItemId == 1)) 
    {
        let success = true;
        let count = 0;
        ItemsData[arrayName].forEach((i) => {
            if (success && item.ItemId == i.ItemId && item.SqlId != i.SqlId) {
                count += i.Count;
                if (count >= itemInfo.Stack) {
                    success = false;
                    window.notificationAdd(4, 9, `${translateText('player1', 'Вы не можете положить')} ${itemInfo.Name}`, 3000);
                }
            }
        })
        if (success) return -1;
        else return -2;
    } else if (arrayName === "other" && (OtherInfoId === otherType.Storage || OtherInfoId === otherType.Case) && item.ItemId != 0) {
        window.notificationAdd(4, 9, translateText('player1', 'Данный склад предназначен лишь для изъятия предметов из него.'), 3000);
        return -2;
    }
    return -1;
}

const maxItemCount = 3;
const getMaxStakcItems = (item, itemInfo, ignoreArrayName = null, ignoreIndex = null) => {
    if (item.ItemId == 0) return true;
    
    // ✅ 1. ПРОВЕРКА ВЕСА
    const maxWeight = 50.0; // Максимальный вес инвентаря в КГ
    let currentWeight = 0;

    // Подсчитываем текущий вес инвентаря
    for (let arrayName in ItemsData) {
        if (arrayName === "inventory") {
            ItemsData[arrayName].forEach((i, idx) => {
                if (i.ItemId == 0) return;
                
                // ✅ ИГНОРИРУЕМ ПЕРЕМЕЩАЕМЫЙ ПРЕДМЕТ
                if (arrayName === ignoreArrayName && idx === ignoreIndex) return;
                
                const iInfo = itemsInfo[i.ItemId];
                if (iInfo) {
                    // ✅ КОНВЕРТИРУЕМ ГРАММЫ В КГ
                    currentWeight += (iInfo.Weight / 1000) * i.Count;
                }
            });
        }
    }

    // Вес добавляемого предмета (в КГ)
    const itemWeight = (itemInfo.Weight / 1000) * item.Count;

    // Проверяем, не превышен ли вес
    if (currentWeight + itemWeight > maxWeight) {
        window.notificationAdd(4, 9, 
            `Слишком тяжело! (${(currentWeight + itemWeight).toFixed(1)}/${maxWeight} кг)`, 
            3000);
        return -1;
    }

    // ✅ 2. ПРОВЕРКА СВОБОДНЫХ КЛЕТОК
    const maxCols = 5;
    const maxRows = 7;
    const matrix = Array.from({ length: maxRows }, () => Array(maxCols).fill(false));

    // Заполняем матрицу занятыми клетками
    for (let arrayName in ItemsData) {
        if (arrayName === "inventory") {
            ItemsData[arrayName].forEach((i, idx) => {
                if (i.ItemId == 0) return;
                
                // ✅ ИГНОРИРУЕМ ПЕРЕМЕЩАЕМЫЙ ПРЕДМЕТ
                if (arrayName === ignoreArrayName && idx === ignoreIndex) return;
                
                const iInfo = itemsInfo[i.ItemId];
                if (!iInfo) return;

                const x = idx % maxCols;
                const y = Math.floor(idx / maxCols);
                const width = iInfo.Width;
                const height = iInfo.Height;

                // Помечаем занятые клетки
                for (let dy = 0; dy < height; dy++) {
                    for (let dx = 0; dx < width; dx++) {
                        const checkY = y + dy;
                        const checkX = x + dx;
                        if (checkY < maxRows && checkX < maxCols) {
                            matrix[checkY][checkX] = true;
                        }
                    }
                }
            });
        }
    }

    // Проверяем, есть ли место для нового предмета
    const itemWidth = itemInfo.Width;
    const itemHeight = itemInfo.Height;
    let canPlace = false;

    for (let y = 0; y < maxRows; y++) {
        for (let x = 0; x < maxCols; x++) {
            // Проверяем, поместится ли предмет начиная с этой позиции
            if (x + itemWidth <= maxCols && y + itemHeight <= maxRows) {
                let free = true;
                for (let dy = 0; dy < itemHeight; dy++) {
                    for (let dx = 0; dx < itemWidth; dx++) {
                        if (matrix[y + dy][x + dx]) {
                            free = false;
                            break;
                        }
                    }
                    if (!free) break;
                }
                if (free) {
                    canPlace = true;
                    break;
                }
            }
        }
        if (canPlace) break;
    }

    if (!canPlace) {
        window.notificationAdd(4, 9, "Недостаточно места в инвентаре", 3000);
        return -1;
    }

    // ✅ ВСЁ ОК - МОЖНО ДОБАВИТЬ
    return 0;
}

         const handleGlobalMouseUp = (event) => {
    if (!visible) return;
    else if (event.which !== 1) return;
    
    if (isMoveBlock) {
        selectItem = defaulSelectItem;
        isMoveBlock = false;
        return;
    }
     else if (selectItem.use === stageItem.move) {
        // ✅ ПРОВЕРКА НА СУЩЕСТВОВАНИЕ ПРЕДМЕТА
        if (hoverItem === defaulHoverItem && 
            tradeInfo.Active === false && 
            selectItem && 
            selectItem !== defaulSelectItem && 
            selectItem.ItemId && 
            selectItem.ItemId !== 0 && // ✅ ДОБАВЛЕНО
            getDropItem(selectItem.arrayName, selectItem.ItemId) !== false) {
            
            const selectIndex = selectItem.index;
            const selectArrayName = selectItem.arrayName;
            
            if (mouseLeaveSelectedItem === true && mainInventoryArea === false) {
                executeClient("client.gamemenu.inventory.drop", selectArrayName, selectIndex);
            }
            itemNoUse(18);
        } 
        else if (hoverItem !== defaulHoverItem && 
            (hoverItem.index !== selectItem.index || hoverItem.arrayName !== selectItem.arrayName)) {
            
            // ✅ ПРОВЕРКА НА СУЩЕСТВОВАНИЕ ПРЕДМЕТА
            if (!selectItem || !selectItem.ItemId || selectItem.ItemId === 0) {
                itemNoUse(36);
                return;
            }
    
    let hoverIndex = hoverItem.index;
    const hoverArrayName = hoverItem.arrayName;
    
    let _hItem = getItemToIndex(hoverIndex, hoverArrayName);
    let _hInfoItem = window.getItem(_hItem.ItemId);
    
    let selectIndex = selectItem.index;
    const selectArrayName = selectItem.arrayName;
    let _sItem = getItemToIndex(selectIndex, selectArrayName);
    let _sInfoItem = window.getItem(_sItem.ItemId);

    const itemConfig = itemsInfo[selectItem.ItemId] || {};
const itemWidth = selectItem.isTurn ? (itemConfig.Height || 1) : (itemConfig.Width || 1);
const itemHeight = selectItem.isTurn ? (itemConfig.Width || 1) : (itemConfig.Height || 1);

if (!checkCanPlaceItem(hoverIndex, hoverArrayName, itemWidth, itemHeight, selectItem.index, selectItem.arrayName)) {
    itemNoUse(37);
    window.notificationAdd(4, 9, "Недостаточно места для размещения предмета", 3000);
    return;
}
    let returnMove = -1;
    if (!_hItem.use || hoverArrayName === "with_trade") {
        itemNoUse(19);
        window.notificationAdd(4, 9, translateText('player1', 'Данный слот не доступен!'), 3000);
        return;
    } else if ((hoverArrayName === "accessories" || hoverArrayName === "fastSlots") && selectArrayName !== "inventory") {
        itemNoUse(20);
        window.notificationAdd(4, 9, translateText('player1', 'Сначала переложите предмет в собственный инвентарь!'), 3000);
        return;
    } else if ((selectArrayName === "accessories" || selectArrayName === "fastSlots") && hoverArrayName !== "inventory") {
        itemNoUse(21);
        window.notificationAdd(4, 9, translateText('player1', 'Сначала переложите предмет в собственный инвентарь!'), 3000);
        return;
    } else if (hoverArrayName === "other" && OtherInfo.Id === otherType.Nearby) {
        executeClient("client.gamemenu.inventory.drop", selectArrayName, selectIndex);   
        itemNoUse(18);
        return;
    }          
    
    if (hoverArrayName !== selectArrayName && (returnMove = isMove(hoverIndex, hoverArrayName, _sItem, _sInfoItem)) == -2) {
        itemNoUse(22);
        return;
    }
    
    if (hoverArrayName === "other" && OtherInfo.Id === otherType.Tent && OtherInfo.IsMyTent) {
        executeClient("client.gamemenu.inventory.stack", selectArrayName, selectIndex, 2, _sItem.Count);
        itemNoUse(18);
        return;
    }  

    if (returnMove !== -1) {
        hoverIndex = returnMove;
        _hItem = getItemToIndex(hoverIndex, hoverArrayName);
        _hInfoItem = window.getItem(_hItem.ItemId);
        if (isMove(hoverIndex, hoverArrayName, _sItem, _sInfoItem) == -2) {
            itemNoUse(23);
            return;
        }
    }
    returnMove = -1;
    
    if (hoverArrayName !== selectArrayName && (returnMove = isMove(selectIndex, selectArrayName, _hItem, _hInfoItem)) == -2) {
        itemNoUse(24);
        return;
    }

    if (returnMove !== -1) {
        selectIndex = returnMove;
        _sItem = getItemToIndex(selectIndex, selectArrayName);
        _sInfoItem = window.getItem(_sItem.ItemId);
    
        if (isMove(selectIndex, selectArrayName, _hItem, _hInfoItem) == -2) {
            itemNoUse(25);
            return;
        }
    }

    let MaxStakcItems = 0;
    if ((hoverArrayName !== "other" && hoverArrayName !== "backpack") && 
    (selectArrayName === "other" || selectArrayName === "backpack") && 
    ![0, 237, 238, 239, 240, 241, 242, 245, 246, 247].includes(_sItem.ItemId)) {
    
    // ✅ ПЕРЕДАЁМ selectArrayName И selectIndex ЧТОБЫ ИГНОРИРОВАТЬ ПЕРЕМЕЩАЕМЫЙ ПРЕДМЕТ
    MaxStakcItems = getMaxStakcItems(_sItem, _sInfoItem, selectArrayName, selectIndex);
    
    if (MaxStakcItems == -1) {
        itemNoUse(26);
        return;
    }
    }
    if (MaxStakcItems > 0) {
        if (_hItem.ItemId === _sItem.ItemId || _hItem.ItemId === 0) {
            executeClient("client.gamemenu.inventory.move.stack", selectArrayName, selectIndex, hoverArrayName, hoverIndex, MaxStakcItems);
            if (_hItem.ItemId === _sItem.ItemId) {
                _hItem.Count += MaxStakcItems;
                _sItem.Count -= MaxStakcItems;
                setItem(hoverIndex, hoverArrayName, _hItem);
                setItem(selectIndex, selectArrayName, _sItem);
                executeClient("sounds.playInterface", "inventory/drag_drop", 0.05);
            } else {
                _sItem.Count -= MaxStakcItems;
                setItem(selectIndex, selectArrayName, _sItem);
                _hItem = {..._sItem};
                _hItem.Count = MaxStakcItems;
                setItem(hoverIndex, hoverArrayName, _hItem);
                executeClient("sounds.playInterface", "inventory/drag_drop", 0.05);
            }
        } else {
            window.notificationAdd(4, 9, `${translateText('player1', 'Нет места для')} ${_sInfoItem.Name}, ${translateText('player1', 'максимум можно иметь при себе')} - ${_sInfoItem.Stack} ${translateText('player1', 'шт.')}`, 3000);
        }
        itemNoUse(27);
        return;
    }

    MaxStakcItems = 0;
if ((selectArrayName !== "other" && selectArrayName !== "backpack") && 
    (hoverArrayName === "other" || hoverArrayName === "backpack") && 
    ![0, 237, 238, 239, 240, 241, 242, 245, 246, 247].includes(_hItem.ItemId) && 
    _hItem.ItemId != _sItem.ItemId) {
    
    // ✅ ПЕРЕДАЁМ hoverArrayName И hoverIndex
    MaxStakcItems = getMaxStakcItems(_hItem, _hInfoItem, hoverArrayName, hoverIndex);
    
    if (MaxStakcItems == -1) {
        itemNoUse(28);
        return;
    }
    }

    if (MaxStakcItems > 0) {
        if (_hItem.ItemId === _sItem.ItemId) {
            executeClient("client.gamemenu.inventory.move.stack", selectArrayName, selectIndex, hoverArrayName, hoverIndex, MaxStakcItems);
            _sItem.Count += MaxStakcItems;
            _hItem.Count -= MaxStakcItems;
            setItem(hoverIndex, hoverArrayName, _hItem);
            setItem(selectIndex, selectArrayName, _sItem);
            executeClient("sounds.playInterface", "inventory/drag_drop", 0.05);
        } else {
            window.notificationAdd(4, 9, `${translateText('player1', 'Нет места для')} ${_sInfoItem.Name}, ${translateText('player1', 'максимум можно иметь при себе')} - ${_sInfoItem.Stack} ${translateText('player1', 'шт.')}`, 3000);
        }
        itemNoUse(29);
        return;
    }
    

            const canPlace = checkCanPlaceItem(hoverIndex, hoverArrayName, itemWidth, itemHeight, selectItem.index, selectItem.arrayName);

            if (!canPlace) {
                itemNoUse(35);
                window.notificationAdd(4, 9, 'Предмет не помещается в это место!', 3000);
                return;
            }

// ✅ ОТПРАВЛЯЕМ БЕЗ isTurn

    // ✅ ОТПРАВЛЯЕМ БЕЗ isTurn
    executeClient("client.gamemenu.inventory.move", 
        selectArrayName, selectIndex, 
        hoverArrayName, hoverIndex
    );


    if (_hItem.ItemId === _sItem.ItemId && Number(_hInfoItem.Stack) > 1 && Number(_hInfoItem.Stack) > _sItem.Count && Number(_hInfoItem.Stack) > _hItem.Count) {
        const amount = (_hItem.Count === undefined || _hItem.Count < 2 || !isNumber(_hItem.Count)) ? 1 : _hItem.Count;

        if (Number(_hInfoItem.Stack) >= (amount + _sItem.Count)) {
            _sItem.Count += amount;
            setItem(hoverIndex, hoverArrayName, _sItem);
            setItem(selectIndex, selectArrayName, clearSlot);
        } else {
            _hItem.Count = (amount + _sItem.Count) - _hInfoItem.Stack;
            _sItem.Count = _hInfoItem.Stack;
            setItem(hoverIndex, hoverArrayName, _sItem);
            setItem(selectIndex, selectArrayName, _hItem);
        }
    } else {
        setItem(hoverIndex, hoverArrayName, _sItem);
        setItem(selectIndex, selectArrayName, _hItem);
    }
    
    executeClient("sounds.playInterface", "inventory/drag_drop", 0.05);
}
itemNoUse(30, true);
    }
}

const handleGlobalMouseDown = (event) => {
    if (!visible) return;
    else if (event.which !== 1) return;
    else if (selectItem.tent && clickTime >= new Date().getTime()) return;
    else if (selectItem.use === stageItem.useItem && !useInventoryArea) {
        itemNoUse (31);
    }
}

const getItemToIndex = (index, arrayName) => {
    try {
        // ✅ ПРОВЕРКА НА СУЩЕСТВОВАНИЕ МАССИВА
        if (!ItemsData[arrayName]) {
            console.warn(`[getItemToIndex] Array "${arrayName}" does not exist!`);
            return { ...clearSlot };
        }
        
        // ✅ ПРОВЕРКА НА СУЩЕСТВОВАНИЕ ЭЛЕМЕНТА
        if (!ItemsData[arrayName][index]) {
            console.warn(`[getItemToIndex] Item at index ${index} in "${arrayName}" is undefined!`);
            return { ...clearSlot };
        }
        
        return ItemsData[arrayName][index];
    } catch (e) {
        console.error(`[getItemToIndex] Exception: ${e.toString()}`);
        return { ...clearSlot };
    }
}

const unHoverAll = () => {
    for (let arrayName in ItemsData) {
        ItemsData[arrayName].forEach((item, index) => {
            if (item.hover) updateItem(index, arrayName, "hover");                 
        })
    }
}

const isNumber = (value) => {
    return /^[-]?\d+$/.test(value);
}

const updateItem = (index, arrayName, name, value = null) => {
    if (!arrayName && !index) return;
    if (ItemsData[arrayName][index].ItemId != 0) {
        value = (value === null) ? !ItemsData[arrayName][index][name] : value;
        ItemsData[arrayName][index][name] = value;
        return value;
    }
    return -9;
}

// Обновление полного массива item`а
  const setItem = (index, arrayName, item) => {
    if (item.active) item.active = false;
    
   ItemsData[arrayName][index] = {
    ...item,
    Index: index,   // важная строка — сервер и остальной код ожидают Index
    index: index,    // можно оставить для совместимости
    isTurn: item.isTurn || false
};
    
    // ✅ ПЕРЕСОЗДАЁМ МАТРИЦУ ПОСЛЕ КАЖДОГО ИЗМЕНЕНИЯ
   
    
    // ✅ ПЕРЕСЧИТЫВАЕМ ВЕС
    if (arrayName === "inventory" || arrayName === "backpack") {
        recalculateWeight(arrayName);
    }
}

const itemNoUse = (hash, toggled = false) => {
    let hoverIndex = -1,
        hoverArrayName = -1;
        
    if (selectItem !== defaulSelectItem) {
        updateItem(selectItem.index, selectItem.arrayName, "hover", false);
    }

    clickTime = 0;
    selectItem = defaulSelectItem;
    isDragging = false;
        isDraggingModal = false;
    modalPositionX = 0;
    modalPositionY = 0;
    modalWasDragged = false; // ✅ ДОБАВИЛИ СБРОС ФЛАГА


    if (hoverItem !== defaulHoverItem) {
        hoverIndex = hoverItem.index;
        hoverArrayName = hoverItem.arrayName;
    }
    
    if (hoverIndex === -1 && hoverArrayName === -1) {
        infoItem = defaulHoverItem;
    } else {            
        const _Item = getItemToIndex(hoverIndex, hoverArrayName);
        if (_Item.ItemId != 0) {
            infoItem = {
                ..._Item,
                index: hoverIndex,
                arrayName: hoverArrayName
            };
        } else {
            infoItem = defaulHoverItem;
        }
    }

    ItemStack = -1;
    StackValue = 1;
    
    // ✅ УБИРАЕМ ВСЕ HIGHLIGHTS
    document.querySelectorAll('.highlight').forEach(el => {
        el.style.backgroundColor = "";
        el.style.width = "0";
        el.style.height = "0";
    });
}

const fixOutToX = (coordsX, element) => {
    if (!element) return coordsX;
    else if (document.querySelector('.box-inventory')) {
        let mainWidth = document.querySelector('.box-inventory').getBoundingClientRect().width;
        let elementWidth = element.getBoundingClientRect().width;
        if ((elementWidth + coordsX) >= mainWidth) return coordsX - elementWidth;
        return coordsX;
    }
    return coordsX;
}

const fixOutToY = (coordsY, element) => {
    if (!element) return coordsY;
    else if (document.querySelector('.box-inventory')) {
        let mainHeight = document.querySelector('.box-inventory').getBoundingClientRect().height;
        let elementHeight = element.getBoundingClientRect().height;
        if ((coordsY - elementHeight) < 0) return coordsY;
        return coordsY - elementHeight;
    }
    return coordsY;
}

const fixOutToCenter = (coordsX, element) => {
    if (!element) return coordsX;
    let elementWidth = element.getBoundingClientRect().width / 2;
    return coordsX - elementWidth;
}

const fixOutToTop = (coordsY, element) => {
    if (!element) return coordsY;
    let elementHeight = element.getBoundingClientRect().height;
    return coordsY - (elementHeight + (elementHeight * 0.2));
}

const animItems = (index, arrayName) => {
    ItemsData[arrayName][index] = {
        ...ItemsData[arrayName][index],
        anim: false
    };
    
    setTimeout(() => {
        ItemsData[arrayName][index] = {
            ...ItemsData[arrayName][index],
            anim: true
        };
    }, 0);
}

/* Трейд */
const TradeCancel = () => {
    if (tradeInfo.YourStatus) {
        tradeInfo.YourStatus = false;
        tradeInfo.YourStatusChange = false;
        ItemsData.trade.forEach((item, index) => {
            ItemsData.trade[index] = {
                ...ItemsData.trade[index],
                use: true
            };
        });
        executeClient ("client.gamemenu.inventory.trade", 0);
    }
}

const TradeSelect = () => {   
    if (!tradeInfo.YourStatus) {
        let seccuss = false;
        ItemsData.trade.forEach((item, index) => {
            if (selectItem.ItemId !== 0) {
                seccuss = true;
            }
        });

        if (tradeInfo.WithStatus && !seccuss) {// Проверяем, если у нас пустые слоты и второй игрок подтвердил трейд то
            
            ItemsData.with_trade.forEach((item, index) => {
                if (selectItem.ItemId !== 0) {
                    seccuss = true;
                }
            });
            if (!seccuss) { //Если у второго тоже пустые слото то выдаем ошибку
                window.notificationAdd(4, 9, translateText('player1', 'Для начала выберите предмет!'), 3000);
                return;
            }
        }         
        executeClient ("client.gamemenu.inventory.trade", 1);
    } else if (tradeInfo.YourStatus && tradeInfo.WithStatus && !tradeInfo.YourStatusChange) {
        executeClient ("client.gamemenu.inventory.trade", 2);
    }
}

const TradeUpdate = (status) => {
    if (status == -1) {
        tradeInfo.YourStatus = true;
        ItemsData.trade.forEach((item, index) => {
            ItemsData.trade[index] = {
                ...ItemsData.trade[index],
                use: false
            };
        });   
        return;
    }
    if (status == -2) {
        tradeInfo.YourStatusChange = true;
        window.notificationAdd(4, 9, translateText('player1', 'Вы подтвердили свою готовность!'), 3000);
        return;
    }
    let lastWithStatus = tradeInfo.WithStatus;
    if (!status) {
        tradeInfo.WithStatus = false;
        tradeInfo.WithStatusChange = false;
        tradeInfo.YourStatusChange = false;
    }
    else if (status === 1) tradeInfo.WithStatus = true;
    else if (status === 2) tradeInfo.WithStatusChange = true;

    ItemsData.with_trade.forEach((item, index) => {
        ItemsData.with_trade[index] = {
            ...ItemsData.with_trade[index],
            use: tradeInfo.WithStatus ? false : true
        };
    });

    if (lastWithStatus !== tradeInfo.WithStatus) {            
        selectItem = defaulSelectItem;
        isMoveBlock = false;
        if (!tradeInfo.YourStatus) {
            ItemsData.trade.forEach((item, index) => {
                ItemsData.trade[index] = {
                    ...ItemsData.trade[index],
                    use: tradeInfo.WithStatus ? false : true
                };
            });
        }
    }
    if (status === 1 && !tradeInfo.YourStatus) {
        window.notificationAdd(4, 9, `${tradeInfo.WithName} ${translateText('player1', 'выбрал предметы для трейда')}!`, 3000);
    } else if (status === 1 && tradeInfo.YourStatus) {
        window.notificationAdd(4, 9, `${translateText('player1', 'Вы и')} ${tradeInfo.WithName} ${translateText('player1', 'выбрали предметы для трейда')}`, 3000);
    } else if (status === 0) {
        window.notificationAdd(4, 9, `${tradeInfo.WithName} ${translateText('player1', 'выбирает предметы')}`, 3000);
    } else if (status === 2) {
        window.notificationAdd(4, 9, `${tradeInfo.WithName} ${translateText('player1', 'готов к обмену')}`, 3000);
    }
}
let isDraggingModal = false;
let modalDragOffsetX = 0;
let modalDragOffsetY = 0;
let modalPositionX = 0;
let modalPositionY = 0;
let modalWasDragged = false; // ✅ НОВАЯ ПЕРЕМЕННАЯ - БЫЛО ЛИ ПЕРЕТАСКИВАНИЕ

// ✅ НАЧАЛО ПЕРЕТАСКИВАНИЯ ОКНА
// ✅ НАЧАЛО ПЕРЕТАСКИВАНИЯ ОКНА (С ОТЛАДКОЙ)
// ✅ НАЧАЛО ПЕРЕТАСКИВАНИЯ ОКНА (УПРОЩЁННАЯ ВЕРСИЯ)
const handleModalMouseDown = (event) => {
    console.log('[MODAL DRAG] handleModalMouseDown called!', event.target);
    
    // Игнорируем клики на интерактивные элементы
    const isCloseButton = event.target.closest('.close-blockinv');
    const isInput = event.target.closest('.rangeinv__input');
    const isSlider = event.target.closest('.rangeinv-cover');
    const isBody = event.target.closest('.modal-body');
    const isButton = event.target.closest('.modal-body__button');
    
    if (isCloseButton || isInput || isSlider || isButton || isBody) {
        console.log('[MODAL DRAG] Clicked on interactive element - ignoring');
        return;
    }
    
    console.log('[MODAL DRAG] Starting drag!');
    
    isDraggingModal = true;
    
    // ✅ ИЩЕМ РОДИТЕЛЬСКОЕ ОКНО
    const modalElement = event.target.closest('.modal-window');
    if (!modalElement) {
        console.error('[MODAL DRAG] Modal window not found!');
        return;
    }
    
    const rect = modalElement.getBoundingClientRect();
    
    // ✅ ЕСЛИ ОКНО ЕЩЁ НЕ ДВИГАЛИ - ИСПОЛЬЗУЕМ $coords
    if (!modalWasDragged) {
        modalPositionX = rect.left;
        modalPositionY = rect.top;
    }
    
    modalDragOffsetX = event.clientX - rect.left;
    modalDragOffsetY = event.clientY - rect.top;
    
    console.log('[MODAL DRAG] Offsets:', { modalDragOffsetX, modalDragOffsetY });
    console.log('[MODAL DRAG] Current position:', { modalPositionX, modalPositionY });
    
    event.preventDefault();
    event.stopPropagation();
};

// ✅ ПЕРЕМЕЩЕНИЕ ОКНА
const handleModalMouseMove = (event) => {
    if (!isDraggingModal) return;
    
    modalWasDragged = true; // ✅ ПОМЕЧАЕМ, ЧТО ОКНО ДВИГАЛИ
    
    modalPositionX = event.clientX - modalDragOffsetX;
    modalPositionY = event.clientY - modalDragOffsetY;
    
    // Ограничиваем выход за пределы экрана
    const modalWidth = 400;
    const modalHeight = 250;
    
    modalPositionX = Math.max(0, Math.min(modalPositionX, window.innerWidth - modalWidth));
    modalPositionY = Math.max(0, Math.min(modalPositionY, window.innerHeight - modalHeight));
    
    console.log('[MODAL DRAG] Moving to:', { modalPositionX, modalPositionY });
};

// ✅ КОНЕЦ ПЕРЕТАСКИВАНИЯ
const handleModalMouseUp = () => {
    if (isDraggingModal) {
        console.log('[MODAL DRAG] Ended at:', { modalPositionX, modalPositionY });
    }
    isDraggingModal = false;
};
const rangeslidercreate = (max) => {
    StackValue = Math.round(max / 2);
    
    setTimeout(() => {
        const sliderContainer = document.getElementById("stack");
        
        if (!sliderContainer) {
            console.error('[SLIDER] Element #stack not found!');
            return;
        }
        
        // ✅ СОЗДАЁМ СТРУКТУРУ СЛАЙДЕРА
        sliderContainer.innerHTML = `
            <div class="vue-slider-rail">
                <div class="vue-slider-process" style="height: 100%; top: 0px; left: 0%; width: ${(StackValue / max) * 100}%; transition-property: width, left; transition-duration: 0.5s;"></div>
                <div class="vue-slider-dot" 
                     role="slider" 
                     aria-valuenow="${StackValue}" 
                     aria-valuemin="1" 
                     aria-valuemax="${max}" 
                     aria-orientation="horizontal" 
                     tabindex="0"
                     style="width: 14px; height: 14px; transform: translate(-50%, -50%); top: 50%; left: ${(StackValue / max) * 100}%; transition: left 0.5s;">
                    <div class="vue-slider-dot-handle"></div>
                </div>
            </div>
        `;
        
        const rail = sliderContainer.querySelector('.vue-slider-rail');
        const dot = sliderContainer.querySelector('.vue-slider-dot');
        const process = sliderContainer.querySelector('.vue-slider-process');
        
        let isDragging = false;
        
        // ✅ ОБНОВЛЕНИЕ ЗНАЧЕНИЯ
        const updateValue = (newValue) => {
            StackValue = Math.max(0, Math.min(max, Math.round(newValue)));
            const percent = (StackValue / max) * 100;
            
            dot.style.left = `${percent}%`;
            process.style.width = `${percent}%`;
            dot.setAttribute('aria-valuenow', StackValue);
        };
        
        // ✅ КЛИК ПО RAIL
        const handleRailClick = (e) => {
            const rect = rail.getBoundingClientRect();
            const x = e.clientX - rect.left;
            const percent = x / rect.width;
            const newValue = Math.round(percent * max);
            updateValue(newValue);
        };
        
        // ✅ DRAG СЛАЙДЕРА
        const handleMouseDown = (e) => {
            isDragging = true;
            e.preventDefault();
        };
        
        const handleMouseMove = (e) => {
            if (!isDragging) return;
            
            const rect = rail.getBoundingClientRect();
            const x = e.clientX - rect.left;
            const percent = Math.max(0, Math.min(1, x / rect.width));
            const newValue = Math.round(percent * max);
            updateValue(newValue);
        };
        
        const handleMouseUp = () => {
            isDragging = false;
        };
        
        // ✅ СОБЫТИЯ
        rail.addEventListener('click', handleRailClick);
        dot.addEventListener('mousedown', handleMouseDown);
        document.addEventListener('mousemove', handleMouseMove);
        document.addEventListener('mouseup', handleMouseUp);
        
        // ✅ КЛАВИАТУРА
        dot.addEventListener('keydown', (e) => {
            if (e.key === 'ArrowLeft' || e.key === 'ArrowDown') {
                e.preventDefault();
                updateValue(StackValue - 1);
            } else if (e.key === 'ArrowRight' || e.key === 'ArrowUp') {
                e.preventDefault();
                updateValue(StackValue + 1);
            }
        });
        
        console.log('[SLIDER] Custom slider created with max:', max);
    }, 100);
}

const createRangeSlider = () => {
    rangeslider.create(document.getElementById("invOpacity"), {min: 0, max: 1, value: invOpacity, step: 0.1, onSlide: (value, percent, position) => {
        invOpacity = value;
    }});
}
const entityMap = {
    '&': '&amp;',
    '<': '&lt;',
    '>': '&gt;',
    '"': '&quot;',
    "'": '&#39;',
    '/': '&#x2F;',
    '`': '&#x60;',
    '=': '&#x3D;'
};

const escapeHtml = (str) => {
    return String(str).replace(/[&<>"'`=\/]/g, function (s) {
        return entityMap[s];
    });
}
const getName = (Item, arrayName) => {
    const _infoItem = window.getItem (Item.ItemId);
    let name = escapeHtml (_infoItem.Name);
    if (Item.ItemId == -9 && arrayName !== "accessories") {
        name += `<span>Состояние: ${Item.Data}</span>`;
    }
    else if (Item.ItemId == 19 && Item.Data.split("_")) {
        name += `<span>${Item.Data.split("_")[0]} | ${Item.Data.split("_")[1]}</span>`;
    } 
    else if (_infoItem.Stack > 1 && Item.Count > 1) {
        name += ` | ${Item.Count} шт.`;
    } else if (_infoItem.functionType === ItemType.Modification && Item.Data.split("_").length) {
        let dataParse = Item.Data.split("_");
        if (WeaponHashToItem [dataParse[0]]) name += `<span>Weapon: ${window.getItem (WeaponHashToItem [dataParse[0]]).Name}</span>`;
    } else if (Item.ItemId == 220) {
        name += `<span>${Item.Data}</span>`;
    }
    else if (Item.ItemId == 234 || Item.ItemId == 235 || Item.ItemId == 236 || Item.ItemId == 244
        || Item.ItemId == 225 || Item.ItemId == 229 || Item.ItemId == 249) {
        let ItemValue = 300;

        switch (Item.ItemId) {
            case 234:
                ItemValue = 300;
                break;
            case 235:
                ItemValue = 1248;
                break;
            case 236:
                ItemValue = 2250;
                break;
            case 244:
                ItemValue = 1250;
                break;
            case 225:
                ItemValue = 100;
                break;
            case 229:
                ItemValue = 420;
                break;
            case 249:
                ItemValue = 1000;
                break;
        }
        
        name += `<span>${translateText('player1', 'Состояние')}: ${weaponCondition (Item.Data, wMaxHP [Item.ItemId])}%</span>`;
    }
    else if (Item.ItemId == ItemId.SimCard || Item.ItemId == ItemId.VehicleNumber)
        name += `<span>${Item.Data}</span>`;
    return name;
}

const getNameToData = (Item, arrayName) => {
    const _infoItem = window.getItem (Item.ItemId);
    let name = "";
    if (_infoItem.functionType === ItemType.Weapons) {
        return Item.Data;
    }
    return name;
}

const getDropItem  = (arrayName, ItemId) => {
    if (arrayName === "fastSlots") return false;
    switch (ItemId) {
       // case 2: return false;
        //case 243: return false;
    }
    return true;
}


const getItemsUse  = (Item) => {
    if (Item.arrayName !== "inventory" && Item.arrayName !== "accessories" && Item.arrayName !== "fastSlots") return false;
    else if (Item.arrayName === "accessories" && (Item.ItemId === 12 || Item.ItemId === 15)) return false;
    const _infoItem = window.getItem (Item.ItemId);
    if (_infoItem.functionType === ItemType.Clothes || _infoItem.functionType === ItemType.Weapons || _infoItem.functionType === ItemType.MeleeWeapons || _infoItem.functionType === ItemType.Alco) return true;
    else if (Item.ItemId == 41 && ((OtherInfo.Id !== otherType.None && OtherInfo.Id !== otherType.Key) || tradeInfo.Active)) return false;
    switch (Item.ItemId) {
        case 220:
        case 4:
        case 41:
        case 19:
        case 13:
        case 6:
        case 14:
        case 9:
        case 2:
        case 1:
        case 280:
        case 7:
        case 11:
        case 16:
        case 5:
        case 8:
        case 10:
        case 3:
        case 40:
        case 12:
        case 225:
        case 15:
        case 248:
        case 229:
        case ItemId.SimCard:return true;
        //case 249: return true;
    }
    return false;
}

const getItemsClickInfo = (info) => {
    let _infoItem = window.getItem (info.ItemId);
    if (info.arrayName === "accessories") return `${translateText('player1', 'снять')}`;
    else if (_infoItem.functionType === ItemType.Clothes) return `${translateText('player1', 'надеть')}`;
    else if (info.arrayName !== "fastSlots" && (_infoItem.functionType === ItemType.Weapons || _infoItem.functionType === ItemType.MeleeWeapons) && ItemToWeaponHash [info.ItemId] && wComponents [ItemToWeaponHash [info.ItemId]] && wComponents [ItemToWeaponHash [info.ItemId]].Components) return `${translateText('player1', 'модификации')}`;
    else if (info.arrayName !== "fastSlots" && (_infoItem.functionType === ItemType.Weapons || _infoItem.functionType === ItemType.MeleeWeapons)) return `${translateText('player1', 'взять')}`;
    else if (_infoItem.functionType === ItemType.Alco || _infoItem.functionType === ItemType.Water) return `${translateText('player1', 'выпить')}`;
    else if (_infoItem.functionType === ItemType.Eat) return `${translateText('player1', 'съесть')}`;
    else if (info.ItemId == 41 && OtherInfo.Id === otherType.None) return `${translateText('player1', 'открыть')}`;
    else if ((OtherInfo.Id === otherType.wComponents || OtherInfo.Id === otherType.Key) && OtherSqlId && Number (OtherSqlId) === Number (info.SqlId)) return `${translateText('player1', 'закрыть')}`;
    else if ((info.ItemId == 225 || info.ItemId == 229) && OtherInfo.Id === otherType.None) return `${translateText('player1', 'курить')}`;
    else if (_infoItem.functionType === ItemType.Cases) return `${translateText('player1', 'открыть')}`;
    else if (info.ItemId == ItemId.SimCard) return `${translateText('player1', 'Вставить')}`;
    return `${translateText('player1', 'использовать')}`;
}

const onItemsHands = () => {
    if (selectItem.use === stageItem.useItem) {
        const selectIndex = selectItem.index;
        const selectArrayName = selectItem.arrayName;

        executeClient ("client.gamemenu.inventory.hands", selectArrayName, selectIndex);
        itemNoUse (32);
    }
}

const getToPut = (ItemId) => {
    switch (ItemId) {
        case 234:
        case 235:
        case 236:
        case 237:
        case 238:
        case 239:
        case 240:
        case 241:
        case 242:
        case 248:
        case 229: return false;
        //case 249: return false;
    }
    return true;
}

const onToPut = () => {
    if (selectItem.use === stageItem.useItem) {
        const selectIndex = selectItem.index;
        const selectArrayName = selectItem.arrayName;

        executeClient ("client.gamemenu.inventory.toput", selectArrayName, selectIndex);
        itemNoUse (33);
    }
}

const handleMouseDownBlock = (event, eClass, arrayName) => {
    /*if (event.which == 1) {
        if (selectItem.use === stageItem.none) {
            itemNoUse (34);

            const target = document.querySelector('.box-inventory .' + eClass).getBoundingClientRect();

            const offsetInElementX = (target.width - (target.right - event.clientX));
            const offsetInElementY = (target.height - (target.bottom - event.clientY));

            selectItem = {
                use: stageItem.moveBlock,
                width: target.width,
                height: target.height,
                offsetInElementX: offsetInElementX,
                offsetInElementY: offsetInElementY,
            } 
            moveBlock[arrayName] = [
                event.clientY - offsetInElementY,
                event.clientX - offsetInElementX,
                //event.clientX - offsetInElementX
            ]

            isMoveBlock = arrayName;

        }
    }*/
}

let boxItemInfo;
let boxInfoLeft = 0;
let boxInfoTop = 0;

$: if (boxItemInfo) {
    boxInfoLeft = fixOutToCenter ($coords.x, boxItemInfo);
    boxInfoTop = fixOutToTop ($coords.y, boxItemInfo);
}

let boxPopup;

const weaponCondition = (hp, maxHp) => {
    const condition = Math.floor((hp / maxHp) * 100);
    if (!condition || isNaN(condition)) {
        return 0;
    }
    return condition;
}

let cursorX = 0;
let cursorY = 0;

function handleMouseMove(event) {
    cursorX = event.clientX;
    cursorY = event.clientY;
}

const onExit = () => {
    executeClient ("client.inventory.Close");
}

const onOpenBattlePass = () => {
    executeClient ("client.battlepass.open");
}



let activeWeapon = null; // ✅ АКТИВНОЕ ОРУЖИЕ В РУКАХ

    

const CounterUpdate = (args, value) => {
    if (userData["timerId" + args])
        clearTimeout (userData["timerId" + args]);
    userData["change" + args] = userData[args] > value ? (0 - (userData[args] - value)) : (value - userData[args]);
    userData[args] = value;
    userData["timerId" + args] = setTimeout (() => {
        userData["timerId" + args] = 0;
        userData["change" + args] = 0;
        if (!userData["target" + args]) {
            userData["target" + args] = new CountUp("target" + args, value);
            //userData["target" + args].start();
            //userData["target" + args].update(value);
        }
        else
            userData["target" + args].update(value);
    }, !userData["target" + args] ? 0 : 5000)
}
let opened = true;
let hp = 100;
let eat = 100;
let water = 100;
let inventoryWeight = 0;
let maxInventoryWeight = 40;
let backpackWeight = 0;
let maxBackpackWeight = 25;

// ✅ РЕАКТИВНЫЕ ВЫЧИСЛЕНИЯ ПРОЦЕНТОВ
$: inventoryPercent = (inventoryWeight / trunkMaxWeight) * 100;
$: backpackPercent = maxBackpackWeight > 0 ? (backpackWeight / maxBackpackWeight) * 100 : 0;

// ✅ ЦВЕТА ИНДИКАТОРОВ
$: inventoryColor = inventoryPercent > 90 ? '#ff0000' : inventoryPercent > 70 ? '#ffaa00' : '#00ff00';
$: backpackColor = backpackPercent > 90 ? '#ff0000' : backpackPercent > 70 ? '#ffaa00' : '#00ff00';

const open = () => opened = true;
const close = () => opened = false;
const updateHealth = (val) => hp = val;
const updateEat = (val) => eat = val;
const updateWater = (val) => water = val;

// После функции updateWater
const updateActiveWeapon = (itemId, sqlId) => {
    if (itemId && itemId !== 0) {
        // ✅ НАХОДИМ ПРЕДМЕТ В ИНВЕНТАРЕ ИЛИ БЫСТРЫХ СЛОТАХ
        let foundItem = null;
        
        for (let arrayName of ["inventory", "fastSlots", "accessories"]) {
            foundItem = ItemsData[arrayName].find(item => 
                item && item.ItemId === itemId && item.SqlId === sqlId
            );
            if (foundItem) break;
        }
        
        activeWeapon = foundItem || null;
    } else {
        activeWeapon = null;
    }
}

    import TrunkInventory from './TrunkInventory.svelte'

// ✅ ПЕРЕМЕННЫЕ ДЛЯ ПЕРЕТАСКИВАНИЯ ОКНА РАЗДЕЛЕНИ
</script>

<svelte:window 
    on:mousemove={handleGlobalMouseMove} 
    on:mousemove={handleMouseMove} 
    on:mousemove={handleModalMouseMove}
    on:mouseup={handleGlobalMouseUp} 
    on:mouseup={handleModalMouseUp}
    on:mousedown={handleGlobalMouseDown} 
    on:keyup={onKeyUp} 
    on:keydown={onKeyDown} 
/>
{#if visible}
{#if OtherInfo.Id === 1 || OtherInfo.Id === 2 || OtherInfo.Id === 3 || OtherInfo.Id === 4 || OtherInfo.Id === 5 || OtherInfo.Id === 6 || OtherInfo.Id === 10 || OtherInfo.Id === 12 || OtherInfo.Id === 13}
        <TrunkInventory
            {OtherInfo}
            {ItemsData}
            bind:searchText
            {onExit}
            {handleMouseDown}
            {handleSlotMouseUp}
            {handleSlotMouseEnter}
            {handleSlotMouseLeave}
            bind:mainInventoryArea
            {getItemSize}
            {cdn}
            maxWeight={trunkMaxWeight}
        />
    {:else}
    <div class="inventory-interface full-width full-height" data-v-29f6b6db>
        
        <!-- Click Menu (Context Menu) -->
        

        <!-- Hover Block -->
        <!-- ✅ HOVER BLOCK (УЛУЧШЕННЫЙ) -->
{#if (infoItem !== defaulHoverItem && selectItem.use !== stageItem.move)}
    {@const _infoItem = window.getItem(infoItem.ItemId)}
    {@const isWeapon = _infoItem.functionType === ItemType.Weapons || _infoItem.functionType === ItemType.MeleeWeapons}
    {@const isClothes = _infoItem.functionType === ItemType.Clothes}
    {@const hasCondition = infoItem.ItemId === -9 || infoItem.ItemId === 234 || infoItem.ItemId === 235 || infoItem.ItemId === 236 || infoItem.ItemId === 244 || infoItem.ItemId === 225 || infoItem.ItemId === 229 || infoItem.ItemId === 249}
    
    <div class="hover-block" data-v-29f6b6db 
        style="opacity: 1; left: {fixOutToX(cursorX + 20)}px; top: {fixOutToY(cursorY)}px;">
        <div class="hover-block-body column-block" data-v-29f6b6db>
            <!-- ✅ НАЗВАНИЕ И ОПИСАНИЕ -->
            <div class="title" data-v-29f6b6db>
                <div data-v-29f6b6db>{@html getName(infoItem, infoItem.arrayName)}</div>
                <div class="hover-block-body__text-description" data-v-29f6b6db>
                    {_infoItem.Description}
                </div>
            </div>
            
            <!-- ✅ МОДИФИКАЦИИ (ТОЛЬКО ДЛЯ ОРУЖИЯ) -->
            {#if isWeapon && ItemToWeaponHash[infoItem.ItemId] && wComponents[ItemToWeaponHash[infoItem.ItemId]]}
                {@const weaponHash = ItemToWeaponHash[infoItem.ItemId]}
                {@const weaponData = infoItem.Data ? infoItem.Data.split('_') : []}
                {@const installedMods = weaponData.slice(1)} <!-- Первый элемент - хеш оружия -->
                
                <div data-v-29f6b6db class="modifications column-block full-width">
                    <span data-v-29f6b6db class="modifications__title">Модификации:</span>
                    <div data-v-29f6b6db class="modifications-list row-block full-width">
                        {#if installedMods.length > 0}
                            {#each installedMods as modHash}
                                {#if modHash && wComponents[weaponHash]?.Components?.[modHash]}
                                    {@const modInfo = wComponents[weaponHash].Components[modHash]}
                                    <div data-v-29f6b6db class="modification" title={modInfo.Name || 'Модификация'}>
                                        <!-- ✅ ИКОНКА МОДИФИКАЦИИ (МОЖНО ДОБАВИТЬ КАРТИНКУ) -->
                                        <div class="modification-icon">•</div>
                                    </div>
                                {:else}
                                    <div data-v-29f6b6db class="modification empty"><!----></div>
                                {/if}
                            {/each}
                        {:else}
                            <!-- ✅ ПУСТЫЕ СЛОТЫ ДЛЯ МОДИФИКАЦИЙ -->
                            {#each Array(5) as _}
                                <div data-v-29f6b6db class="modification empty"><!----></div>
                            {/each}
                        {/if}
                    </div>
                </div>
            {/if}
            
            <!-- ✅ НИЖНЯЯ ПАНЕЛЬ: ВЕС, СОСТОЯНИЕ, ПОЛ -->
            <div class="row-block full-width align-center justify-between" data-v-29f6b6db>
<!-- ✅ ВЕС (БЕЗ ДЕЛЕНИЯ НА 1000, Т.К. УЖЕ В КГ) -->
    <div class="weight row-block align-center" data-v-29f6b6db>
        {#if _infoItem && typeof _infoItem.Weight === 'number'}

        {@const itemWeightKg = _infoItem.Weight} <!-- УЖЕ В КГ! -->
        {@const itemCount = infoItem.Count && typeof infoItem.Count === 'number' ? infoItem.Count : 1}
        {@const totalWeightKg = itemWeightKg * itemCount}
        
        <span class="weight__value" data-v-29f6b6db>
            {totalWeightKg < 0.01 && totalWeightKg > 0 ? '< 0.01' : totalWeightKg.toFixed(2)}
        </span>
        <span class="weight__icon" data-v-29f6b6db>kg</span>
    
{:else}

    <div class="weight row-block align-center" data-v-29f6b6db>
        <span class="weight__value" data-v-29f6b6db>0.00</span>
        <span class="weight__icon" data-v-29f6b6db>kg</span>
    </div>
{/if}    
</div>   
                <!-- ✅ СОСТОЯНИЕ (ДЛЯ БРОНИ, ОРУЖИЯ С ИЗНОСОМ) -->
                {#if hasCondition && infoItem.Data}
                    {@const maxHP = wMaxHP[infoItem.ItemId] || 100}
                    {@const currentHP = parseInt(infoItem.Data) || 0}
                    {@const condition = Math.floor((currentHP / maxHP) * 100)}
                    {@const conditionTag = condition >= 70 ? 'green-tag' : 
                                            condition >= 30 ? 'yellow-tag' : 
                                            condition >= 10 ? 'orange-tag' : 'red-tag'}
                    
                    <div data-v-29f6b6db class="deterioration row-block">
                        <span data-v-29f6b6db class="deterioration__title">Состояние:</span>
                        <div data-v-29f6b6db class="deterioration__value {conditionTag}">
                            {condition}%
                        </div>
                    </div>
                {/if}
                
                <!-- ✅ ПОЛ (ТОЛЬКО ДЛЯ ОДЕЖДЫ) -->
                {#if isClothes}
    {@const itemImageUrl = getPng(infoItem, _infoItem)}
    {@const isFemaleFromUrl = itemImageUrl.includes('/female/')}
    {@const isMaleFromUrl = itemImageUrl.includes('/male/')}
    
    {#if isFemaleFromUrl || isMaleFromUrl}
        <div data-v-29f6b6db class="item-properties align-center __gendered">
            <span data-v-29f6b6db class="gender-text">
                {isFemaleFromUrl ? 'Для женщин' : 'Для мужчин'}
            </span>
            <img data-v-29f6b6db 
                 src="https://cdn.majestic-files.com/public/master/static/img/inventory/{isFemaleFromUrl ? 'female' : 'male'}.svg" 
                 class="gender-icon" 
                 alt="">
        </div>
    {/if}
{/if}
            </div>
        </div>
    </div>
{/if}
<!-- ✅ КОНТЕКСТНОЕ МЕНЮ (РАСШИРЕННОЕ, БЕЗ translateText) -->
{#if selectItem.use === stageItem.useItem && ItemStack === -1}
<div bind:this={boxPopup} class="click-block" data-v-29f6b6db 
    style="top: {fixOutToY ($coords.y)}px; left: {fixOutToX ($coords.x + 10)}px;"
    on:mouseenter={e => useInventoryArea = true} 
    on:mouseleave={e => useInventoryArea = false}>
    
    {#if OtherInfo.Id == otherType.Tent && OtherInfo.IsMyTent && selectItem.arrayName === "other"}
        <!-- ✅ ОСОБЫЙ СЛУЧАЙ: ПАЛАТКА -->
        <div class="button" data-v-29f6b6db on:keypress={() => {}} on:click={onTransfer}>
            Забрать
        </div>
    {:else}
        {@const _infoItem = window.getItem(selectItem.ItemId)}
        
        <!-- ✅ 1. ИСПОЛЬЗОВАТЬ / НАДЕТЬ / СНЯТЬ / ВЗЯТЬ -->
        {#if getItemsUse(selectItem) !== false}
            <div class="button" data-v-29f6b6db on:keypress={() => {}} on:click={onUseItem}>
                {#if selectItem.arrayName === "accessories"}
                    Снять
                {:else if _infoItem.functionType === ItemType.Clothes}
                    Надеть
                {:else if selectItem.arrayName !== "fastSlots" && (_infoItem.functionType === ItemType.Weapons || _infoItem.functionType === ItemType.MeleeWeapons) && ItemToWeaponHash[selectItem.ItemId] && wComponents[ItemToWeaponHash[selectItem.ItemId]] && wComponents[ItemToWeaponHash[selectItem.ItemId]].Components}
                    Модификации
                {:else if selectItem.arrayName !== "fastSlots" && (_infoItem.functionType === ItemType.Weapons || _infoItem.functionType === ItemType.MeleeWeapons)}
                    Взять
                {:else if _infoItem.functionType === ItemType.Alco || _infoItem.functionType === ItemType.Water}
                    Выпить
                {:else if _infoItem.functionType === ItemType.Eat}
                    Съесть
                {:else if selectItem.ItemId == 41 && OtherInfo.Id === otherType.None}
                    Открыть
                {:else if (OtherInfo.Id === otherType.wComponents || OtherInfo.Id === otherType.Key) && OtherSqlId && Number(OtherSqlId) === Number(selectItem.SqlId)}
                    Закрыть
                {:else if (selectItem.ItemId == 225 || selectItem.ItemId == 229) && OtherInfo.Id === otherType.None}
                    Курить
                {:else if _infoItem.functionType === ItemType.Cases}
                    Открыть
                {:else if selectItem.ItemId == ItemId.SimCard}
                    Вставить
                {:else}
                    Использовать
                {/if}
            </div>
        {/if}
        
        <!-- ✅ 2. ДОСТАТЬ В РУКИ (ТОЛЬКО ДЛЯ ОРУЖИЯ В ИНВЕНТАРЕ) -->
        <!-- ✅ 2. ДОСТАТЬ В РУКИ (ТОЛЬКО ДЛЯ ОРУЖИЯ В ИНВЕНТАРЕ) -->
{#if selectItem.arrayName === "inventory" && 
     (_infoItem.functionType === ItemType.Weapons || _infoItem.functionType === ItemType.MeleeWeapons)}
    <div class="button" data-v-29f6b6db on:keypress={() => {}} on:click={() => {
        executeClient("client.gamemenu.inventory.takehands", selectItem.arrayName, selectItem.index);
        itemNoUse(39);
    }}>
        Достать
    </div>
{/if}
        
        <!-- ✅ 3. В БЫСТРЫЙ СЛОТ (ТОЛЬКО ДЛЯ ОРУЖИЯ/ПРЕДМЕТОВ В ИНВЕНТАРЕ) -->
        {#if selectItem.arrayName === "inventory" && 
             (_infoItem.functionType === ItemType.Weapons || 
              _infoItem.functionType === ItemType.MeleeWeapons ||
              selectItem.ItemId === 6 || selectItem.ItemId === 7 || selectItem.ItemId === 8 ||
              selectItem.ItemId === 3 || selectItem.ItemId === 5 || selectItem.ItemId === 9 ||
              selectItem.ItemId === 10 || selectItem.ItemId === 1 || selectItem.ItemId === 280 ||
              selectItem.ItemId === 225 || selectItem.ItemId === 226 || selectItem.ItemId === 227 ||
              selectItem.ItemId === 228 || selectItem.ItemId === 229 || selectItem.ItemId === 230 ||
              selectItem.ItemId === 231 || selectItem.ItemId === 232 || selectItem.ItemId === 233 ||
              selectItem.ItemId === 388 || selectItem.ItemId === 389 || selectItem.ItemId === ItemId.VehicleNumber)}
            <div class="button" data-v-29f6b6db on:keypress={() => {}} on:click={() => {
                let freeSlot = -1;
                
                // Если это маска (ItemId == -1) - слот 4
                if (selectItem.ItemId === -1) {
                    freeSlot = 4;
                    if (ItemsData["fastSlots"][4] && ItemsData["fastSlots"][4].ItemId !== 0) {
                        window.notificationAdd(4, 9, "Слот для маски занят!", 3000);
                        return;
                    }
                } else {
                    // Для остальных - слоты 0-3
                    for (let i = 0; i < 4; i++) {
                        if (!ItemsData["fastSlots"][i] || !ItemsData["fastSlots"][i].ItemId || ItemsData["fastSlots"][i].ItemId === 0) {
                            freeSlot = i;
                            break;
                        }
                    }
                }
                
                if (freeSlot === -1) {
                    window.notificationAdd(4, 9, "Все быстрые слоты заняты!", 3000);
                    return;
                }
                
                executeClient("client.gamemenu.inventory.move", "inventory", selectItem.index, "fastSlots", freeSlot);
                itemNoUse(38);
            }}>
                В быстрый слот
            </div>
        {/if}
        
        <!-- ✅ 4. ПОСТАВИТЬ (ТОЛЬКО ДЛЯ ОПРЕДЕЛЁННЫХ ПРЕДМЕТОВ В ИНВЕНТАРЕ) -->
        {#if getToPut(selectItem.ItemId) !== false && 
             getDropItem(selectItem.arrayName, selectItem.ItemId) !== false && 
             selectItem.arrayName === "inventory"}
            <div class="button" data-v-29f6b6db on:keypress={() => {}} on:click={onToPut}>
                Поставить
            </div>
        {/if}
        
        <!-- ✅ 5. ПОЛОЖИТЬ В РЮКЗАК / ПЕРЕДАТЬ / ВЗЯТЬ -->
        {#if OtherInfo.Id != otherType.Tent && 
             (OtherInfo.Id > otherType.None || 
              (maxSlotBackpack > 0 && ItemsData["backpack"].length) || 
              tradeInfo.Active === true) && 
             selectItem.arrayName !== "fastSlots" && 
             selectItem.arrayName !== "accessories"}
            <div class="button" data-v-29f6b6db on:keypress={() => {}} on:click={onTransfer}>
                {#if selectItem.arrayName === "inventory" && maxSlotBackpack > 0 && ItemsData["backpack"].length && OtherInfo.Id === otherType.None && !tradeInfo.Active}
                    Положить в рюкзак
                {:else if selectItem.arrayName === "other" || selectItem.arrayName === "backpack" || selectItem.arrayName === "trade"}
                    Взять
                {:else}
                    Передать
                {/if}
            </div>
        {:else if OtherInfo.Id == otherType.Tent && OtherInfo.IsMyTent && 
                  (selectItem.arrayName === "inventory" || selectItem.arrayName === "backpack")}
            <div class="button" data-v-29f6b6db on:keypress={() => {}} on:click={onTransfer}>
                Продать
            </div>
        {/if}
        
        <!-- ✅ 6. РАЗДЕЛИТЬ (ТОЛЬКО ДЛЯ СТАКАЮЩИХСЯ ПРЕДМЕТОВ) -->
        {#if selectItem.Count > 1 && selectItem.arrayName !== "fastSlots"}
            <div class="button" data-v-29f6b6db on:keypress={() => {}} on:click={e => {
                ItemStack = 0; 
                rangeslidercreate(selectItem.Count - 1);
            }}>
                Разделить
            </div>
        {/if}
        
        <!-- ✅ 7. ВЫБРОСИТЬ -->
        {#if getDropItem(selectItem.arrayName, selectItem.ItemId) !== false}
            <div class="button" data-v-29f6b6db on:keypress={() => {}} on:click={onDropItem}>
                Выбросить
            </div>
        {/if}
    {/if}
</div>
{/if}
<!-- ✅ ОКНО РАЗДЕЛЕНИЯ ПРЕДМЕТА -->
<!-- ✅ ОКНО РАЗДЕЛЕНИЯ ПРЕДМЕТА -->
{#if ItemStack !== -1 && selectItem.use === stageItem.useItem}
<div data-v-29f6b6db 
     class="modal-window column-block split"
     style="position: fixed; 
            left: {modalWasDragged ? modalPositionX : $coords.x}px; 
            top: {modalWasDragged ? modalPositionY : $coords.y}px; 
            cursor: {isDraggingModal ? 'grabbing' : 'default'}; 
            z-index: 10000;"
     on:mouseenter={() => useInventoryArea = true}
     on:mouseleave={() => useInventoryArea = false}
     on:mousedown={handleModalMouseDown}>  <!-- ✅ ПЕРЕНОСИМ СЮДА! -->
    
    <!-- ✅ ЗАГОЛОВОК (БЕЗ on:mousedown) -->
    <div data-v-29f6b6db 
         class="modal-header full-width align-center">
        <span data-v-29f6b6db class="modal-header__title">
            {#if ItemStack === 0}
                Разделитель
            {:else if ItemStack === 1}
                Выбросить
            {:else if ItemStack === 2}
                Передать
            {/if}
        </span>
    </div>
    
    <!-- ✅ КНОПКА ЗАКРЫТИЯ -->
    <div data-v-29f6b6db class="close-blockinv flex-block" 
         on:click={() => itemNoUse(36)}
         on:keypress={() => {}}>
        <svg data-v-29f6b6db xmlns="http://www.w3.org/2000/svg" width="17.122" height="17.121" viewBox="0 0 17.122 17.121">
            <g transform="translate(1.061 1.061)" stroke="#fff">
                <path d="M0,0,15,15" fill="none" stroke-linecap="square" stroke-miterlimit="10" stroke-width="2"/>
                <path d="M6.929,0l-15,15" transform="translate(8.071)" stroke-linecap="square" stroke-miterlimit="10" stroke-width="2"/>
            </g>
        </svg>
    </div>
    
    <!-- ✅ ТЕЛО ФОРМЫ -->
    <form data-v-29f6b6db class="modal-body full-height full-width column-block"
          on:submit|preventDefault={() => {}}>
        
        <!-- ✅ СЛАЙДЕР -->
        <div data-v-29f6b6db class="rangeinv align-center full-width row-block">
            <input data-v-29f6b6db
                   type="text"
                   maxlength="4"
                   class="rangeinv__input"
                   bind:value={StackValue}
                   on:input={(e) => handleInputStackChange(e.target.value)}
                   on:blur={onBlurStack}>
            
            <div data-v-29f6b6db class="rangeinv-cover">
                <div data-v-29f6b6db
                     id="stack"
                     class="vue-slider vue-slider-ltr rangeinv__slider rangeinv__slider"
                     style="padding: 7px; width: 18.5vh; height: 4px;">
                </div>
            </div>
        </div>
        
        <!-- ✅ КНОПКА ПРИНЯТЬ -->
        <input data-v-29f6b6db
               type="button"
               class="modal-body__button full-width"
               value="Принять"
               on:click={() => {
                   if (ItemStack === 0 || ItemStack === 1 || ItemStack === 2) {
                       onStack();
                   }
               }}>
    </form>
</div>
{/if}
        <!-- Drag & Drop Handler -->
        <!-- Drag & Drop Handler -->
{#if (selectItem.use === stageItem.move)}
    <div class="handler" data-v-29f6b6db 
        style="width: {selectItem.width}px; 
               height: {selectItem.height}px; 
               left: {$coords.x - selectItem.offsetInElementX}px; 
               top: {$coords.y - selectItem.offsetInElementY}px;">
        <div class="handler_static" data-v-29f6b6db>
            <div class="picture-handler" data-v-29f6b6db 
                style="width: {selectItem.width}px; 
                       height: {selectItem.height}px;">
                
                <div class="picture-handler__picture" data-v-29f6b6db
                    style="background-image: url({getPng(selectItem, window.getItem(selectItem.ItemId))});">
                </div>
            </div>
        </div>
    </div>
{/if}

        <!-- Main Inventory -->
       
    <div class="main-inventory full-width full-height" data-v-29f6b6db>
        <div class="inventory row-block align-center" data-v-29f6b6db>
            <div style="position: fixed; top: 10px; right: 10px; background: rgba(0,0,0,0.8); color: white; padding: 15px; z-index: 9999; font-size: 12px;">
        <h3>DEBUG INFO</h3>
        <p>InventoryWeight: {inventoryWeight}</p>
        <p>MaxInventoryWeight: {maxInventoryWeight}</p>
        <p>BackpackWeight: {backpackWeight}</p>
        <p>MaxBackpackWeight: {maxBackpackWeight}</p>
        <hr>
        <p>charData.InventoryWeight: {$charData?.InventoryWeight}</p>
        <p>charData.MaxInventoryWeight: {$charData?.MaxInventoryWeight}</p>
    </div>
            <!-- ========================================= -->
            <!-- LEFT COLUMN: ОКРУЖЕНИЕ + РЮКЗАК -->
            <!-- ========================================= -->
            <div class="column-block" data-v-29f6b6db>
                
                <!-- ОКРУЖЕНИЕ (19 линий x 5 слотов = 95 слотов) -->
                <div class="inventory-col environment column-block {maxSlotBackpack > 0 ? 'environment-with-backpack' : ''}" data-v-29f6b6db>
                    <div class="border-block full-width full-height" data-v-29f6b6db></div>
                    <div class="general-title align-center justify-between" data-v-29f6b6db>
                        <span data-v-29f6b6db>Окружение</span>
                        <div class="row-block align-center" data-v-29f6b6db>
                            <img data-v-29f6b6db src="https://cdn.majestic-files.com/public/master/static/img/inventory/accepted.png" alt="">
                        </div>
                    </div>
                    <div class="scrollable-wrapper" data-v-29f6b6db id="vs-7-0" 
                         on:mouseenter={e => mainInventoryArea = true} 
                         on:mouseleave={e => mainInventoryArea = false}>
                        <div class="scroll-up" data-v-29f6b6db></div>
                        <div class="scroll-down" data-v-29f6b6db></div>
                        <div class="container full-width" data-v-29f6b6db>
                            <div class="inv-block" data-v-29f6b6db>
                                {#each Array(19) as _, lineIndex}
                                    <div class="line" data-v-29f6b6db>
                                        {#each Array(6) as _, slotIndex}
                                            {@const index = lineIndex * 6 + slotIndex}
                                            {@const item = ItemsData["other"][index]}
                                            
                                            <div class="slot" data-v-29f6b6db
                                                track-by="$index"
                                                data-position="7" 
                                                data-id="0" 
                                                data-x={slotIndex} 
                                                data-y={lineIndex}
                                                on:mousedown={(event) => handleMouseDown(event, index, "other")}
                                                on:mouseup={handleSlotMouseUp}
                                                on:mouseenter={(event) => handleSlotMouseEnter(event, index, "other")}
                                                on:mouseleave={handleSlotMouseLeave}>
                                                
                                                <!-- ✅ FILL - ПРЕДМЕТ -->
                                                {#if item && item.ItemId != 0 && item.Index === index}

                                                    <div class="fill active" data-v-29f6b6db
                                                         style="{getItemSize(item)}">
                                                         
                                                        <div class="item-properties row-block" data-v-29f6b6db>
                                                            {#if item.fraction}
                                                                <img src="{cdn}/img/inventory/job.png" alt="" class="fraction-icon" />
                                                            {:else if item.gender != null}
                                                                <img src="{cdn}/img/inventory/{item.gender ? 'female' : 'male'}.svg" alt="" class="fraction-icon" />
                                                            {/if}
                                                        </div>

                                                        <div class="picture-handler" data-v-29f6b6db
                                                             style="{getItemSize(item, true)}">
                                                            <div class="picture-handler__picture" data-v-29f6b6db
                                                                data-picture="true"
                                                                style="background-image: url({getPng(item, itemsInfo[item.ItemId])})">
                                                            </div>
                                                        </div>
                                                        
                                                        {#if item.Count > 1}
                                                            <div class="amount" data-v-29f6b6db>{item.Count}</div>
                                                        {/if}
                                                        
                                                        <div class="fill-border" data-v-29f6b6db></div>
                                                    </div>
                                                {/if}
                                                
                                                <!-- ✅ HIGHLIGHT И BORDER - ВСЕГДА -->
                                                <div class="highlight" data-v-29f6b6db></div>
                                                <div class="border" data-v-29f6b6db></div>
                                            </div>
                                        {/each}
                                    </div>
                                {/each}
                            </div>
                        </div>
                    </div>
                </div>

                <!-- РЮКЗАК (6 линий x 5 слотов = 30 слотов) -->
                {#if maxSlotBackpack > 0 && ItemsData["backpack"].length}
                    <div class="inventory-col backpack" data-v-29f6b6db>
                        <div class="general-title row-block align-center justify-between" data-v-29f6b6db style="padding-top: 0px;">
                            <div class="row-block full-width align-center" data-v-29f6b6db>
                                <span data-v-29f6b6db>Рюкзак</span>
                            
                            <div class="weight row-block align-center" data-v-29f6b6db>
        <span data-v-29f6b6db class="weight__text-current" style="color: {backpackColor}">
            {backpackWeight.toFixed(1)}
        </span>
        <span data-v-29f6b6db class="weight__text-max align-center">
            &nbsp;/ {maxBackpackWeight} <span data-v-29f6b6db class="kg">kg</span>
        </span>
    </div></div>
                            <div data-v-29f6b6db="">
                               <div data-v-29f6b6db="" class="take-off align-center" 
                     on:click={() => {
                         // ✅ ПРОВЕРЯЕМ, ЕСТЬ ЛИ РЮКЗАК НА ПЕРСОНАЖЕ
                         const bagItem = ItemsData["accessories"][clothes.Bags.slotId];
                         
                         if (!bagItem || !bagItem.ItemId || bagItem.ItemId === 0) {
                             window.notificationAdd(4, 9, "На вас нет рюкзака!", 3000);
                             return;
                         }
                         
                         // ✅ ПРОВЕРЯЕМ, ПУСТОЙ ЛИ РЮКЗАК
                         const hasItemsInBackpack = ItemsData["backpack"].some(item => 
                             item && item.ItemId && item.ItemId !== 0
                         );
                         
                         if (hasItemsInBackpack) {
                             window.notificationAdd(4, 9, "Сначала освободите рюкзак!", 3000);
                             return;
                         }
                         
                         // ✅ ИЩЕМ СВОБОДНОЕ МЕСТО В ИНВЕНТАРЕ
                         const freeSlot = findFreeSlot("inventory", bagItem);
                         
                         if (freeSlot === -1) {
                             window.notificationAdd(4, 9, "Недостаточно места в инвентаре!", 3000);
                             return;
                         }
                         
                         // ✅ СНИМАЕМ РЮКЗАК (ПЕРЕМЕЩАЕМ В ИНВЕНТАРЬ)
                         executeClient("client.gamemenu.inventory.move", "accessories", clothes.Bags.slotId, "inventory", freeSlot);
                     }}>
                                   <span data-v-29f6b6db="" class="take-off__title">Снять</span>
                                </div>
                            </div>
                        </div>
                        <div class="scrollable-wrapper" data-v-29f6b6db id="vs-18" 
                             on:mouseenter={e => mainInventoryArea = true} 
                             on:mouseleave={e => mainInventoryArea = false}>
                            <div class="scroll-up" data-v-29f6b6db></div>
                            <div class="scroll-down" data-v-29f6b6db></div>
                            <div class="container full-width" data-v-29f6b6db>
                                <div class="inv-block" data-v-29f6b6db>
                                    {#each Array(8) as _, lineIndex}
                                        <div class="line" data-v-29f6b6db>
                                            {#each Array(6) as _, slotIndex}
                                                {@const index = lineIndex * 6 + slotIndex}
                                                {@const item = ItemsData["backpack"][index]}
                                                
                                                <div class="slot" data-v-29f6b6db
                                                    track-by="$index"
                                                    data-position="18" 
                                                    data-id="132" 
                                                    data-x={slotIndex} 
                                                    data-y={lineIndex}
                                                    on:mousedown={(event) => handleMouseDown(event, index, "backpack")}
                                                    on:mouseup={handleSlotMouseUp}
                                                    on:mouseenter={(event) => handleSlotMouseEnter(event, index, "backpack")}
                                                    on:mouseleave={handleSlotMouseLeave}>
                                                    
                                                    <!-- ✅ FILL - ПРЕДМЕТ -->
                                                    {#if item && item.ItemId != 0}
                                                        <div class="fill active" data-v-29f6b6db
                                                             style="{getItemSize(item)}">
                                                             
                                                            <div class="item-properties row-block" data-v-29f6b6db>
                                                                {#if item.fraction}
                                                                    <img src="{cdn}/img/inventory/job.png" alt="" class="fraction-icon" />
                                                                {:else if item.gender != null}
                                                                    <img src="{cdn}/img/inventory/{item.gender ? 'female' : 'male'}.svg" alt="" class="fraction-icon" />
                                                                {/if}
                                                            </div>

                                                            <div class="picture-handler" data-v-29f6b6db
                                                                 style="{getItemSize(item, true)}">
                                                                <div class="picture-handler__picture" data-v-29f6b6db
                                                                    data-picture="true"
                                                                    style="background-image: url({getPng(item, itemsInfo[item.ItemId])})">
                                                                </div>
                                                            </div>
                                                            
                                                            {#if item.Count > 1}
                                                                <div class="amount" data-v-29f6b6db>{item.Count}</div>
                                                            {/if}
                                                            
                                                            <div class="fill-border" data-v-29f6b6db></div>
                                                        </div>
                                                    {/if}
                                                    
                                                    <div class="highlight" data-v-29f6b6db></div>
                                                    <div class="border" data-v-29f6b6db></div>
                                                </div>
                                            {/each}
                                        </div>
                                    {/each}
                                </div>
                            </div>
                        </div>
                    </div>
                {/if}
            </div>

            <!-- ========================================= -->
            <!-- CENTER COLUMN: ПЕРСОНАЖ -->
            <!-- ========================================= -->
            <div class="inventory-col character full-height" data-v-29f6b6db>
                <div class="name full-width" data-v-29f6b6db>{selectCharData.Name}</div>
                
                <div class="player-data column-block" data-v-29f6b6db>
                    <div class="row-block full-width justify-between" data-v-29f6b6db>
                        <!-- Left Clothes -->
                        <!-- Left Clothes -->
<div class="objects column-block" data-v-29f6b6db>
    {#each [
        {type: "head", slotId: clothes.Hats.slotId},
        {type: "tops", slotId: clothes.Tops.slotId},
        {type: "decals", slotId: clothes.Accessories.slotId},
        {type: "legs", slotId: clothes.Legs.slotId}
    ] as cloth}
        {@const hasItem = ItemsData["accessories"][cloth.slotId] && ItemsData["accessories"][cloth.slotId].ItemId != 0}
        
        <div class="cloth" data-v-29f6b6db
            track-by="$index"
            data-position="9" 
            data-tag={cloth.type}
            style="{hasItem ? '' : `background-image: url('https://cdn.majestic-files.com/public/master/static/img/inventory/clothes/v2/${cloth.type}.svg');`}"
            on:mousedown={(event) => handleMouseDown(event, cloth.slotId, "accessories")}
            on:mouseup={handleSlotMouseUp}
            on:mouseenter={(event) => handleSlotMouseEnter(event, cloth.slotId, "accessories")}
            on:mouseleave={handleSlotMouseLeave}>
            
            {#if hasItem}
                <div class="picture-handler" data-v-29f6b6db>
                    <div class="picture-handler__picture" data-v-29f6b6db
                        style="background-image: url({getPng(ItemsData['accessories'][cloth.slotId], itemsInfo[ItemsData['accessories'][cloth.slotId].ItemId])})">
                    </div>
                </div>
            {/if}
            
            <div class="highlight" data-v-29f6b6db></div>
            <div class="border" data-v-29f6b6db></div>
        </div>
    {/each}
</div>

<!-- Gender Image -->
<div class="gender" data-v-29f6b6db>
    <img data-v-29f6b6db
        class="full-width full-height" 
        src="https://cdn.majestic-files.com/public/master/static/img/inventory/{$charGender ? 'female' : 'male'}.png" 
        alt="">
</div>

<!-- Right Clothes -->
<div class="objects column-block" data-v-29f6b6db>
    {#each [
        {type: "glasses", slotId: clothes.Glasses.slotId},
        {type: "undershirts", slotId: clothes.Undershirts.slotId},
        {type: "shoes", slotId: clothes.Shoes.slotId},
        {type: "gloves", slotId: clothes.Torsos.slotId}
    ] as cloth}
        {@const hasItem = ItemsData["accessories"][cloth.slotId] && ItemsData["accessories"][cloth.slotId].ItemId != 0}
        
        <div class="cloth" data-v-29f6b6db
            track-by="$index"
            data-position="9" 
            data-tag={cloth.type}
            style="{hasItem ? '' : `background-image: url('https://cdn.majestic-files.com/public/master/static/img/inventory/clothes/v2/${cloth.type}.svg');`}"
            on:mousedown={(event) => handleMouseDown(event, cloth.slotId, "accessories")}
            on:mouseup={handleSlotMouseUp}
            on:mouseenter={(event) => handleSlotMouseEnter(event, cloth.slotId, "accessories")}
            on:mouseleave={handleSlotMouseLeave}>
            
            {#if hasItem}
                <div class="picture-handler" data-v-29f6b6db>
                    <div class="picture-handler__picture" data-v-29f6b6db
                        style="background-image: url({getPng(ItemsData['accessories'][cloth.slotId], itemsInfo[ItemsData['accessories'][cloth.slotId].ItemId])})">
                    </div>
                </div>
            {/if}
            
            <div class="highlight" data-v-29f6b6db></div>
            <div class="border" data-v-29f6b6db></div>
        </div>
    {/each}
</div>
                    </div>

                    <!-- Bottom Accessories -->
                    <div class="objects bottom row-block" data-v-29f6b6db>
    {#each [
        {type: "watches", slotId: clothes.Watches.slotId},
        {type: "masks", slotId: clothes.Masks.slotId},
        {type: "ears", slotId: clothes.Ears.slotId},
        {type: "bracelets", slotId: clothes.Bracelets.slotId},
        {type: "accessories", slotId: clothes.Suit.slotId}
    ] as cloth}
        {@const hasItem = ItemsData["accessories"][cloth.slotId] && ItemsData["accessories"][cloth.slotId].ItemId != 0}
        
        <div class="slot cloth" data-v-29f6b6db
            track-by="$index"
            data-position="9" 
            data-tag={cloth.type}
            style="{hasItem ? '' : `background-image: url('https://cdn.majestic-files.com/public/master/static/img/inventory/clothes/v2/${cloth.type}.svg');`}"
            on:mousedown={(event) => handleMouseDown(event, cloth.slotId, "accessories")}
            on:mouseup={handleSlotMouseUp}
            on:mouseenter={(event) => handleSlotMouseEnter(event, cloth.slotId, "accessories")}
            on:mouseleave={handleSlotMouseLeave}>
            
            {#if hasItem}
                <div class="picture-handler" data-v-29f6b6db>
                    <div class="picture-handler__picture" data-v-29f6b6db
                        style="background-image: url({getPng(ItemsData['accessories'][cloth.slotId], itemsInfo[ItemsData['accessories'][cloth.slotId].ItemId])})">
                    </div>
                </div>
            {/if}
            
            <div class="highlight" data-v-29f6b6db></div>
            <div class="border" data-v-29f6b6db></div>
        </div>
    {/each}
</div>

                    <!-- Indicators -->
                    <div class="indicators column-block" data-v-29f6b6db>
                        <div class="state-block align-center hunger" data-v-29f6b6db>
                            <img data-v-29f6b6db class="state-block__picture" src="https://cdn.majestic-files.com/public/master/static/img/inventory/indicators/v2/hunger.svg" alt="">
                            <progress data-v-29f6b6db class="state-block__progress" max="100" min="0" value={eat}></progress>
                            <div class="state-block__value" data-v-29f6b6db>{eat}</div>
                        </div>
                        <div class="state-block align-center water" data-v-29f6b6db>
                            <img data-v-29f6b6db class="state-block__picture" src="https://cdn.majestic-files.com/public/master/static/img/inventory/indicators/v2/water.svg" alt="">
                            <progress data-v-29f6b6db class="state-block__progress" max="100" min="0" value={water}></progress>
                            <div class="state-block__value" data-v-29f6b6db>{water}</div>
                        </div>
                        <div class="state-block align-center health" data-v-29f6b6db>
                            <img data-v-29f6b6db class="state-block__picture" src="https://cdn.majestic-files.com/public/master/static/img/inventory/indicators/v2/health.svg" alt="">
                            <progress data-v-29f6b6db class="state-block__progress" max="100" min="0" value={hp}></progress>
                            <div class="state-block__value" data-v-29f6b6db>{hp}</div>
                        </div>
                    </div>
                </div>

<!-- Weapon Slot -->
<div class="weapon" data-v-29f6b6db>
    <div class="slot cloth" data-v-29f6b6db data-position="19">
        {#if activeWeapon && activeWeapon.ItemId && activeWeapon.ItemId !== 0}
            {@const weaponInfo = itemsInfo[activeWeapon.ItemId]}
            
            <!-- ✅ РАСЧЁТ СОСТОЯНИЯ ОРУЖИЯ -->
            {@const weaponCondition = activeWeapon.Data && wMaxHP[activeWeapon.ItemId] 
                ? Math.floor((parseInt(activeWeapon.Data) / wMaxHP[activeWeapon.ItemId]) * 100) 
                : 100}
            {@const weaponTag = weaponCondition >= 70 ? 'green-tag' : 
                               weaponCondition >= 30 ? 'yellow-tag' : 
                               weaponCondition >= 10 ? 'orange-tag' : 'red-tag'}
            
            <!-- ✅ ВЕС ОРУЖИЯ -->
            {@const weaponWeight = weaponInfo ? ((weaponInfo.Weight || 0) / 1000).toFixed(1) : 0}
            
            <div class="picture-handler" data-v-29f6b6db>
                <div class="picture-handler__picture" data-v-29f6b6db
                    style="background-image: url({getPng(activeWeapon, weaponInfo)})">
                </div>
                
                <!-- ✅ СОСТОЯНИЕ ОРУЖИЯ -->
                {#if wMaxHP[activeWeapon.ItemId]}
                    <div data-v-29f6b6db class="item-state {weaponTag}">{weaponCondition}%</div>
                {/if}
                
                <!-- ✅ ВЕС ОРУЖИЯ -->
                <div data-v-29f6b6db class="weight row-block align-center">
                    <div data-v-29f6b6db class="weight__value">{weaponWeight}</div>
                    <div data-v-29f6b6db class="kg">kg</div>
                </div>
                
                <!-- ✅ КНОПКИ УПРАВЛЕНИЯ -->
                <div data-v-29f6b6db class="control-buttons full-width full-height row-block">
                    <!-- ✅ КНОПКА 1: ВЫБРОСИТЬ -->
                    <div data-v-29f6b6db class="control-button"
     on:click|stopPropagation={() => {
         if (!activeWeapon || !activeWeapon.ItemId) {
             console.error('[WEAPON DROP] No active weapon!');
             return;
         }
         
         console.log('[WEAPON DROP] Dropping active weapon');
         
         // ✅ ИСПОЛЬЗУЕМ СПЕЦИАЛЬНУЮ КОМАНДУ ДЛЯ ВЫБРОСА ОРУЖИЯ ИЗ РУК
         executeClient("client.weapon.dropFromHands");
     }}>
                        <svg data-v-29f6b6db xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 20 20">
                            <path d="M16.563,2.5H13.125V1.875A1.875,1.875,0,0,0,11.25,0H8.75A1.875,1.875,0,0,0,6.875,1.875V2.5H3.438A1.563,1.563,0,0,0,1.875,4.063v1.25a.625.625,0,0,0,.625.625h15a.625.625,0,0,0,.625-.625V4.063A1.563,1.563,0,0,0,16.563,2.5ZM8.125,1.875A.626.626,0,0,1,8.75,1.25h2.5a.626.626,0,0,1,.625.625V2.5H8.125Z"/>
                            <path d="M3.061,7.188a.2.2,0,0,0-.2.2l.516,10.822A1.873,1.873,0,0,0,5.254,20h9.491a1.873,1.873,0,0,0,1.873-1.786l.516-10.822a.2.2,0,0,0-.2-.2ZM12.5,8.75a.625.625,0,0,1,1.25,0v8.125a.625.625,0,0,1-1.25,0Zm-3.125,0a.625.625,0,0,1,1.25,0v8.125a.625.625,0,0,1-1.25,0Zm-3.125,0a.625.625,0,0,1,1.25,0v8.125a.625.625,0,0,1-1.25,0Z"/>
                        </svg>
                    </div>
                    
                    <!-- ✅ КНОПКА 2: ВЕРНУТЬ В ИНВЕНТАРЬ -->
                    <div data-v-29f6b6db class="control-button"
     on:click|stopPropagation={() => {
         if (!activeWeapon || !activeWeapon.ItemId) {
             console.error('[WEAPON RETURN] No active weapon!');
             return;
         }
         
         console.log('[WEAPON RETURN] Returning weapon to inventory');
         
         // ✅ ИСПОЛЬЗУЕМ КОМАНДУ "УБРАТЬ ОРУЖИЕ"
         executeClient("client.weapon.takeweapon");
     }}>
                        <svg data-v-29f6b6db xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 20 20">
                            <path d="M10.593,4.742A11.181,11.181,0,0,0,.007,15.859V20l1.481-3.449a10.788,10.788,0,0,1,9.1-5.95V15.34l9.4-7.684L10.593,0Z"/>
                        </svg>
                    </div>
                </div>
            </div>
        {:else}
            <!-- ✅ ПУСТОЙ СЛОТ -->
            <div class="empty-item full-width full-height column-block" data-v-29f6b6db>
                <img data-v-29f6b6db class="empty-item__picture" src="https://cdn.majestic-files.com/public/master/static/img/inventory/empty/weapon.svg" alt="">
                <span data-v-29f6b6db class="empty-item__title">Активные предметы</span>
            </div>
        {/if}
        
        <div class="highlight" data-v-29f6b6db></div>
        <div class="border" data-v-29f6b6db></div>
    </div>
</div>

<!-- Armor & Bag -->
<div class="wear-items row-block full-width justify-between" data-v-29f6b6db>
    <!-- БРОНЕЖИЛЕТ -->
    <div class="wear-item" data-v-29f6b6db>
        {#if ItemsData["accessories"][clothes.Armors.slotId]}
            {@const armorItem = ItemsData["accessories"][clothes.Armors.slotId]}
            {@const hasArmor = armorItem && armorItem.ItemId != 0}
            
            <!-- ✅ РАСЧЁТ СОСТОЯНИЯ БРОНИ -->
            {@const armorCondition = hasArmor && armorItem.Data ? parseInt(armorItem.Data) : 0}
            {@const armorTag = armorCondition >= 70 ? 'green-tag' : 
                               armorCondition >= 30 ? 'yellow-tag' : 
                               armorCondition >= 10 ? 'orange-tag' : 'red-tag'}
            
            <!-- ✅ ВЕС БРОНИ (В КГ) -->
            {@const armorWeight = hasArmor ? ((itemsInfo[armorItem.ItemId]?.Weight || 0) / 1000).toFixed(1) : 0}
            
            <div class="slot cloth" data-v-29f6b6db 
                data-position="9" 
                data-tag="armor"
                on:mousedown={(event) => handleMouseDown(event, clothes.Armors.slotId, "accessories")}
                on:mouseup={handleSlotMouseUp}
                on:mouseenter={(event) => handleSlotMouseEnter(event, clothes.Armors.slotId, "accessories")}
                on:mouseleave={handleSlotMouseLeave}>
                
                {#if hasArmor}
                    <div class="picture-handler" data-v-29f6b6db>
                        <div class="picture-handler__picture" data-v-29f6b6db
                            style="background-image: url({getPng(armorItem, itemsInfo[armorItem.ItemId])})">
                        </div>
                        
                        <!-- ✅ СОСТОЯНИЕ БРОНИ -->
                        <div data-v-29f6b6db class="item-state {armorTag}">{armorCondition}%</div>
                        
                        <!-- ✅ ВЕС БРОНИ -->
                        <div data-v-29f6b6db class="weight row-block align-center">
                            <div data-v-29f6b6db class="weight__value">{armorWeight}</div>
                            <div data-v-29f6b6db class="kg">kg</div>
                        </div>
                        
                        <!-- ✅ КНОПКИ УПРАВЛЕНИЯ -->
                        <div data-v-29f6b6db class="control-buttons full-width full-height row-block">
                            <!-- ✅ КНОПКА 1: ВЫБРОСИТЬ БРОНЮ -->
                            <div data-v-29f6b6db class="control-button" 
                                 on:click|stopPropagation={() => {
                                     executeClient("client.gamemenu.inventory.drop", "accessories", clothes.Armors.slotId);
                                 }}>
                                
                                <svg data-v-29f6b6db xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 20 20">
                                    <path d="M16.563,2.5H13.125V1.875A1.875,1.875,0,0,0,11.25,0H8.75A1.875,1.875,0,0,0,6.875,1.875V2.5H3.438A1.563,1.563,0,0,0,1.875,4.063v1.25a.625.625,0,0,0,.625.625h15a.625.625,0,0,0,.625-.625V4.063A1.563,1.563,0,0,0,16.563,2.5ZM8.125,1.875A.626.626,0,0,1,8.75,1.25h2.5a.626.626,0,0,1,.625.625V2.5H8.125Z"/>
                                    <path d="M3.061,7.188a.2.2,0,0,0-.2.2l.516,10.822A1.873,1.873,0,0,0,5.254,20h9.491a1.873,1.873,0,0,0,1.873-1.786l.516-10.822a.2.2,0,0,0-.2-.2ZM12.5,8.75a.625.625,0,0,1,1.25,0v8.125a.625.625,0,0,1-1.25,0Zm-3.125,0a.625.625,0,0,1,1.25,0v8.125a.625.625,0,0,1-1.25,0Zm-3.125,0a.625.625,0,0,1,1.25,0v8.125a.625.625,0,0,1-1.25,0Z"/>
                                </svg>
                            </div>
                            
                            <!-- ✅ КНОПКА 2: ВЕРНУТЬ В ИНВЕНТАРЬ -->
                            <div data-v-29f6b6db class="control-button"
                                 on:click|stopPropagation={() => {
                                     const freeSlot = findFreeSlot("inventory", armorItem);
                                     
                                     if (freeSlot === -1) {
                                         window.notificationAdd(4, 9, "Недостаточно места в инвентаре!", 3000);
                                         return;
                                     }
                                     
                                     executeClient("client.gamemenu.inventory.move", "accessories", clothes.Armors.slotId, "inventory", freeSlot);
                                 }}>
                                <svg data-v-29f6b6db xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 20 20">
                                    <path d="M10.593,4.742A11.181,11.181,0,0,0,.007,15.859V20l1.481-3.449a10.788,10.788,0,0,1,9.1-5.95V15.34l9.4-7.684L10.593,0Z"/>
                                </svg>
                            </div>
                        </div>
                    </div>
                {:else}
                    <div class="empty-item full-width full-height column-block" data-v-29f6b6db>
                        <img data-v-29f6b6db class="empty-item__picture" src="https://cdn.majestic-files.com/public/master/static/img/inventory/empty/armour.svg" alt="">
                        <span data-v-29f6b6db class="empty-item__title">Бронежилет</span>
                    </div>
                {/if}
                
                <div class="highlight" data-v-29f6b6db></div>
                <div class="border" data-v-29f6b6db></div>
            </div>
        {/if}
    </div>
    
    <!-- РЮКЗАК -->
    <div class="wear-item" data-v-29f6b6db>
        {#if ItemsData["accessories"][clothes.Bags.slotId]}
            {@const bagItem = ItemsData["accessories"][clothes.Bags.slotId]}
            {@const hasBag = bagItem && bagItem.ItemId != 0}
            
            <div class="slot cloth" data-v-29f6b6db 
                data-position="9" 
                data-tag="bags"
                on:mousedown={(event) => handleMouseDown(event, clothes.Bags.slotId, "accessories")}
                on:mouseup={handleSlotMouseUp}
                on:mouseenter={(event) => handleSlotMouseEnter(event, clothes.Bags.slotId, "accessories")}
                on:mouseleave={handleSlotMouseLeave}>
                
                {#if hasBag}
                    <div class="picture-handler" data-v-29f6b6db>
                        <div class="picture-handler__picture" data-v-29f6b6db
                            style="background-image: url({getPng(bagItem, itemsInfo[bagItem.ItemId])})">
                        </div>
                        
                        <!-- ✅ КНОПКИ УПРАВЛЕНИЯ РЮКЗАКОМ -->
                        <div data-v-29f6b6db class="control-buttons full-width full-height row-block">
                            <!-- ✅ КНОПКА 1: ВЫБРОСИТЬ РЮКЗАК -->
                            <div data-v-29f6b6db class="control-button"
                                 on:click|stopPropagation={() => {
                                     executeClient("client.gamemenu.inventory.drop", "accessories", clothes.Bags.slotId);
                                 }}>
                                <svg data-v-29f6b6db xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 20 20">
                                    <path d="M16.563,2.5H13.125V1.875A1.875,1.875,0,0,0,11.25,0H8.75A1.875,1.875,0,0,0,6.875,1.875V2.5H3.438A1.563,1.563,0,0,0,1.875,4.063v1.25a.625.625,0,0,0,.625.625h15a.625.625,0,0,0,.625-.625V4.063A1.563,1.563,0,0,0,16.563,2.5ZM8.125,1.875A.626.626,0,0,1,8.75,1.25h2.5a.626.626,0,0,1,.625.625V2.5H8.125Z"/>
                                    <path d="M3.061,7.188a.2.2,0,0,0-.2.2l.516,10.822A1.873,1.873,0,0,0,5.254,20h9.491a1.873,1.873,0,0,0,1.873-1.786l.516-10.822a.2.2,0,0,0-.2-.2ZM12.5,8.75a.625.625,0,0,1,1.25,0v8.125a.625.625,0,0,1-1.25,0Zm-3.125,0a.625.625,0,0,1,1.25,0v8.125a.625.625,0,0,1-1.25,0Zm-3.125,0a.625.625,0,0,1,1.25,0v8.125a.625.625,0,0,1-1.25,0Z"/>
                                </svg>
                            </div>
                            
                            <!-- ✅ КНОПКА 2: ВЕРНУТЬ В ИНВЕНТАРЬ -->
                            <div data-v-29f6b6db class="control-button"
                                 on:click|stopPropagation={() => {
                                     const freeSlot = findFreeSlot("inventory", bagItem);
                                     
                                     if (freeSlot === -1) {
                                         window.notificationAdd(4, 9, "Недостаточно места в инвентаре!", 3000);
                                         return;
                                     }
                                     
                                     executeClient("client.gamemenu.inventory.move", "accessories", clothes.Bags.slotId, "inventory", freeSlot);
                                 }}>
                                
                                <svg data-v-29f6b6db xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 20 20">
                                    <path d="M10.593,4.742A11.181,11.181,0,0,0,.007,15.859V20l1.481-3.449a10.788,10.788,0,0,1,9.1-5.95V15.34l9.4-7.684L10.593,0Z"/>
                                </svg>
                            </div>
                        </div>
                    </div>
                {:else}
                    <div class="empty-item full-width full-height column-block" data-v-29f6b6db>
                        <img data-v-29f6b6db class="empty-item__picture" src="https://cdn.majestic-files.com/public/master/static/img/inventory/empty/backpack.svg" alt="">
                        <span data-v-29f6b6db class="empty-item__title">Рюкзак</span>
                    </div>
                {/if}
                
                <div class="highlight" data-v-29f6b6db></div>
                <div class="border" data-v-29f6b6db></div>
            </div>
        {/if}
    </div>
</div>
                <!-- Fast Slots -->
                <div class="fast-slots row-block justify-between" data-v-29f6b6db>
                    {#each ItemsData["fastSlots"] as item, index}
                        <div class="fast-slot" data-v-29f6b6db
                            track-by="$index"
                            data-position="20"
                            on:mousedown={(event) => handleMouseDown(event, index, "fastSlots")}
                            on:mouseup={handleSlotMouseUp}
                            on:mouseenter={(event) => handleSlotMouseEnter(event, index, "fastSlots")}
                            on:mouseleave={handleSlotMouseLeave}>
                            
                            {#if item && item.ItemId != 0}
                                <div class="picture-handler" data-v-29f6b6db
                                     >
                                    <div class="picture-handler__picture" data-v-29f6b6db
                                        style="background-image: url({getPng(item, itemsInfo[item.ItemId])})">
                                    </div>
                                </div>
                            {/if}
                            
                            <div class="fast-slot__text-index" data-v-29f6b6db>{index + 1}</div>
                            <div class="border" data-v-29f6b6db></div>
                        </div>
                    {/each}
                </div>
            </div>

            <!-- ========================================= -->
            <!-- RIGHT COLUMN: ИНВЕНТАРЬ -->
            <!-- ========================================= -->
            <div class="inventory-col" data-v-29f6b6db>
                <div class="general-title row-block align-center justify-between" data-v-29f6b6db>
                    <span data-v-29f6b6db>Инвентарь</span>
                    <div class="row-block align-center" data-v-29f6b6db>
                        <div class="weight row-block align-center" data-v-29f6b6db>
            <span data-v-29f6b6db class="weight__text-current" style="color: {inventoryColor}">
                {inventoryWeight.toFixed(1)}
            </span>
            <span data-v-29f6b6db class="weight__text-max align-center">
                &nbsp;/ {trunkMaxWeight} <span data-v-29f6b6db class="kg">kg</span>
            </span>
        </div>
        <div class="close-blockinv flex-block" data-v-29f6b6db on:click={onExit}>
            <svg data-v-29f6b6db xmlns="http://www.w3.org/2000/svg" width="17.122" height="17.121" viewBox="0 0 17.122 17.121">
  <g transform="translate(1.061 1.061)" stroke="#fff">
    <path d="M0,0,15,15" fill="none" stroke-linecap="square" stroke-miterlimit="10" stroke-width="2"/>
    <path d="M6.929,0l-15,15" transform="translate(8.071)" stroke-linecap="square" stroke-miterlimit="10" stroke-width="2"/>
  </g>
</svg>
        </div>
    </div>
                </div>
                
                <div class="scrollable-wrapper" data-v-29f6b6db id="vs-1" 
                     on:mouseenter={e => mainInventoryArea = true} 
                     on:mouseleave={e => mainInventoryArea = false}>
                    <div class="scroll-up" data-v-29f6b6db></div>
                    <div class="scroll-down" data-v-29f6b6db></div>
                    <div class="container full-width" data-v-29f6b6db>
                        <div class="inv-block" data-v-29f6b6db>
                            {#each Array(17) as _, lineIndex}
                                <div class="line" data-v-29f6b6db>
                                    {#each Array(6) as _, slotIndex}
                                        {@const index = lineIndex * 6 + slotIndex}
                                        {@const item = ItemsData["inventory"][index]}
                                        
                                        <div class="slot" data-v-29f6b6db
                                            track-by="$index"
                                            data-position="1" 
                                            data-x={slotIndex} 
    data-y={lineIndex}
    on:mousedown={(event) => handleMouseDown(event, index, "inventory")}
    on:mouseup={handleSlotMouseUp}
    on:mouseenter={(event) => handleSlotMouseEnter(event, index, "inventory")}
    on:mouseleave={handleSlotMouseLeave}>
                                            
                                            <!-- ✅ FILL - ПРЕДМЕТ -->
                                            {#if item && item.ItemId != 0}
                                                <div class="fill active" data-v-29f6b6db
                                                     style="{getItemSize(item)}">
                                                     
                                                    <div class="item-properties row-block" data-v-29f6b6db>
                                                        {#if item.fraction}
                                                            <img src="{cdn}/img/inventory/job.png" alt="" class="fraction-icon" />
                                                        {:else if item.gender != null}
                                                            <img src="{cdn}/img/inventory/{item.gender ? 'female' : 'male'}.svg" alt="" class="fraction-icon" />
                                                        {/if}
                                                    </div>

                                                    <div class="picture-handler" data-v-29f6b6db
                                                         style="{getItemSize(item, true)}">
                                                        <div class="picture-handler__picture" data-v-29f6b6db
                                                            data-picture="true"
                                                            style="background-image: url({getPng(item, itemsInfo[item.ItemId])})">
                                                        </div>
                                                    </div>
                                                    
                                                    {#if item.Count > 1}
                                                        <div class="amount" data-v-29f6b6db>{item.Count}</div>
                                                    {/if}
                                                    
                                                    <div class="fill-border" data-v-29f6b6db></div>
                                                </div>
                                            {/if}
                                            
                                            <!-- ✅ HIGHLIGHT И BORDER - ВСЕГДА -->
                                            <div class="highlight" data-v-29f6b6db></div>
                                            <div class="border" data-v-29f6b6db></div>
                                        </div>
                                    {/each}
                                </div>
                            {/each}
                        </div>
                    </div>
                </div>
            </div>

        </div>
    </div>

    </div>
    {/if}
    {/if}