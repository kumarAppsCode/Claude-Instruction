# R01 – AppModule (Application-level JavaScript)

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Application · **Configured at:** Application → JavaScript (class `AppModule`, called as `$functions.<name>` in the app and `$application.functions.<name>` from flows / pages) · **Technology:** VBCS / Fusion VBS

## Purpose
Single shared module for: client encryption (`encryptJs`), CDN loaders (CryptoJS, SheetJS), date helpers, base64 download helper, Smart Search DOM helpers, and a log switch.

## When to use
Every application – copy as-is. This is the approved baseline; do not change the encryption logic without confirmation (MAIN §3.2).

## Per-application change
None. (The `Smart Search` helpers assume element ids with the prefix `freq_smartsearch`; change only if the page uses another id.)

## Function index
| Function | Used by | Notes |
|---|---|---|
| `encryptJs(plain, key, time, unit)` | `encryptAC`, `authCodeAc` | Format in MAIN §3.2. Rejects falsy values (cast ids with `String()`). Throws `Encryption Error: …` |
| `loadCryptoJS()` / `tryLoadCDN()` | `encryptJs` | CryptoJS 4.1.1 from cdnjs |
| `loadXLSX()` / `tryLoadXLSXCDN()` / `tryAlternativeXLSXCDN()` | constructor, export chains | SheetJS 0.20.3 from sheetjs CDN, fallback unpkg 0.18.5; sets `window.XLSX` through RequireJS |
| `downloadFile(base64, name, type)` | PDF download chain (R09) | creates a temporary `<a>` and clicks it |
| `getSysdate()` / `getSysDateCroptime()` | pages | `YYYY-MM-DD` |
| `loadSmartSearch(order)` | page load chain (R08) | re-orders filter chips after render |
| `updateSmartSearchPlaceHolder(text)` | page load chain (R08) | MutationObserver, stops after 5 s |
| `clearSmartSearch()` / `clearAllSmartSearchChips()` | reset chain (R08) | clicks the chip close anchors |
| `log / logError / logWarn` | all | silent when `DEBUG_MODE = false` |

## Known observations (do not silently fix)
- `loadXLSX()` is called un-awaited from the constructor, so `window.XLSX` may not be ready on first use (the export chain checks and waits).
- `tryLoadXLSXCDN` sets `urlArgs: "bust=" + time` in a global `requirejs.config`, which cache-busts every later module load.
- `clearAllSmartSearchChips` uses `console.warn` directly (ignores `DEBUG_MODE`).
- `encryptJs` truthiness check rejects `0`.

## Code (SAMPLE, as uploaded)
**Source file:** `0_WebAppJsCode.Js`

```javascript
/* global requirejs */
define([
  'oj-sp/spectra-shell/config/config'
], (config) => {
  'use strict';

  class AppModule {

    constructor() {
      this.CryptoJS = null;
      this.cryptoLoaded = false;
      
      // ✅ LOGGING CONTROL - Set to false to disable all logs
      this.DEBUG_MODE = false;  // Change to false to turn off logs
      
      this.log("🔧 AppModule initialized");
        // Load XLSX on initialization
        this.loadXLSX();
    }


// =====================================================
// 📊 Load XLSX Library
// =====================================================
async loadXLSX() {
  if (this.xlsxLoaded && this.XLSX) {
    this.log("✅ XLSX already loaded");
    return true;
  }

  try {
    this.log("📦 Loading XLSX from CDN...");
    
    const cdnLoaded = await this.tryLoadXLSXCDN();
    if (cdnLoaded) {
      this.log("✅ XLSX loaded successfully from CDN");
      return true;
    }
    
    throw new Error("Failed to load XLSX from CDN");
    
  } catch (error) {
    this.logError("❌ Error loading XLSX:", error);
    return false;
  }
}

async tryLoadXLSXCDN() {
  return new Promise((resolve) => {
    // Configure RequireJS for XLSX
    requirejs.config({
      paths: {
        'xlsx': 'https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min'
      },
      shim: {
        'xlsx': {
          exports: 'XLSX'
        }
      },
      // Prevent caching issues
      urlArgs: "bust=" + (new Date()).getTime()
    });

    requirejs(['xlsx'], 
      (XLSX) => {
        if (XLSX) {
          this.XLSX = XLSX;
          this.xlsxLoaded = true;
          this.log("✅ XLSX loaded successfully");
          resolve(true);
        } else {
          this.logError("❌ XLSX loaded but undefined");
          resolve(false);
        }
      }, 
      (error) => {
        this.logError("❌ Failed to load XLSX via RequireJS:", error);
        // Try alternative CDN
        this.tryAlternativeXLSXCDN().then(resolve);
      }
    );
  });
}

async tryAlternativeXLSXCDN() {
  return new Promise((resolve) => {
    requirejs.config({
      paths: {
        'xlsx-alt': 'https://unpkg.com/xlsx@0.18.5/dist/xlsx.full.min'
      },
      shim: {
        'xlsx-alt': {
          exports: 'XLSX'
        }
      }
    });

    requirejs(['xlsx-alt'], 
      (XLSX) => {
        if (XLSX) {
          this.XLSX = XLSX;
          this.xlsxLoaded = true;
          this.log("✅ XLSX loaded from alternative CDN");
          resolve(true);
        } else {
          this.logError("❌ All CDN attempts failed");
          resolve(false);
        }
      }, 
      (error) => {
        this.logError("❌ Alternative CDN also failed:", error);
        resolve(false);
      }
    );
  });
}

// =====================================================
// 🛠️ Excel end
// =====================================================


    // =====================================================
    // 🛠️ LOGGING UTILITY
    // =====================================================
    
    log(...args) {
      if (this.DEBUG_MODE) {
        console.log(...args);
      }
    }
    
    logError(...args) {
      if (this.DEBUG_MODE) {
        console.error(...args);
      }
    }
    
    logWarn(...args) {
      if (this.DEBUG_MODE) {
        console.warn(...args);
      }
    }

    // =====================================================
    // 🔐 Load CryptoJS (CDN Only)
    // =====================================================
    
    async loadCryptoJS() {
      if (this.cryptoLoaded && this.CryptoJS) {
        this.log("✅ CryptoJS already loaded");
        return true;
      }

      try {
        this.log("📦 Loading CryptoJS from CDN...");
        
        const cdnLoaded = await this.tryLoadCDN();
        if (cdnLoaded) {
          this.log("✅ CryptoJS loaded successfully from CDN");
          return true;
        }
        
        throw new Error("Failed to load CryptoJS from CDN");
        
      } catch (error) {
        this.logError("❌ Error loading CryptoJS:", error);
        return false;
      }
    }

    // =====================================================
    // 🌐 Load from CDN
    // =====================================================
    
    async tryLoadCDN() {
      return new Promise((resolve) => {
        requirejs.config({
          paths: {
            'crypto-js-cdn': 'https://cdnjs.cloudflare.com/ajax/libs/crypto-js/4.1.1/crypto-js.min'
          }
        });

        requirejs(['crypto-js-cdn'], 
          (CryptoJS) => {
            if (CryptoJS) {
              this.CryptoJS = CryptoJS;
              this.cryptoLoaded = true;
              resolve(true);
            } else {
              resolve(false);
            }
          }, 
          (error) => {
            this.logError("❌ Failed to load CDN CryptoJS:", error.message);
            resolve(false);
          }
        );
      });
    }

    // =====================================================
    // 🔐 ENCRYPTION FUNCTION
    // =====================================================
    
    async encryptJs(plainText, customKey, time, unit) {
      try {
        // Load CryptoJS if not loaded
        if (!this.cryptoLoaded) {
          this.log("🔄 Loading CryptoJS from CDN...");
          const loaded = await this.loadCryptoJS();
          if (!loaded) {
            throw new Error("Failed to load CryptoJS library");
          }
        }

        if (!this.CryptoJS) {
          throw new Error("CryptoJS library not available");
        }

        this.log("🔐 Starting encryption...");
        
        // Validate parameters
        if (!plainText || !customKey || !time || !unit) {
          throw new Error("Missing required parameters");
        }
        
        // Convert object to JSON string if needed
        let dataToEncrypt = plainText;
        if (typeof plainText === 'object' && plainText !== null) {
          dataToEncrypt = JSON.stringify(plainText);
        }
        
        // Parse encryption key
        const parsedKey = this.CryptoJS.enc.Utf8.parse(customKey);
        
        // Calculate expiry time
        const expiryTime = this.calculateExpiryTime(time, unit);
        const expiryString = this.formatTimestamp(expiryTime);
        
        // Combine expiry time with data
        const dataWithTime = expiryString + '|' + dataToEncrypt;
        
        // Generate random IV
        const iv = this.CryptoJS.lib.WordArray.random(16);
        
        // Encrypt
        const encrypted = this.CryptoJS.AES.encrypt(dataWithTime, parsedKey, {
          mode: this.CryptoJS.mode.CBC,
          padding: this.CryptoJS.pad.Pkcs7,
          iv: iv
        });
        
        // Combine IV and ciphertext
        const ivAndEncrypted = iv.concat(encrypted.ciphertext);
        
        // Convert to Base64
        const base64Result = ivAndEncrypted.toString(this.CryptoJS.enc.Base64);
        
        // URL-safe Base64 encoding
        let urlSafeResult = base64Result.replace(/[\r\n]/g, '');
        urlSafeResult = urlSafeResult.replace(/=/g, '');
        urlSafeResult = urlSafeResult.replace(/\+/g, '-');
        urlSafeResult = urlSafeResult.replace(/\//g, '_');
        
        this.log("✅ Encryption successful");
        return urlSafeResult;
        
      } catch (error) {
        this.logError("❌ Encryption error:", error);
        throw new Error('Encryption Error: ' + error.message);
      }
    }

    // =====================================================
    // 🛠️ HELPER FUNCTIONS
    // =====================================================
    
    calculateExpiryTime(value, unit) {
      const now = new Date();
      const timeUnit = unit.toUpperCase();
      
      switch(timeUnit) {
        case 'SECOND':
          now.setSeconds(now.getSeconds() + value);
          break;
        case 'MINUTE':
          now.setMinutes(now.getMinutes() + value);
          break;
        case 'HOUR':
          now.setHours(now.getHours() + value);
          break;
        case 'DAY':
          now.setDate(now.getDate() + value);
          break;
        default:
          now.setMinutes(now.getMinutes() + value);
      }
      
      return now;
    }
    
    formatTimestamp(date) {
      const year = date.getFullYear();
      const month = String(date.getMonth() + 1).padStart(2, '0');
      const day = String(date.getDate()).padStart(2, '0');
      const hours = String(date.getHours()).padStart(2, '0');
      const minutes = String(date.getMinutes()).padStart(2, '0');
      const seconds = String(date.getSeconds()).padStart(2, '0');
      
      return `${year}-${month}-${day} ${hours}:${minutes}:${seconds}`;
    }

    // =====================================================
    // 📥 UTILITY FUNCTIONS
    // =====================================================
    
    downloadFile(base64String, name, type) {
      let applicationType = "data:" + type + ";base64,";
      let finalContent = applicationType + base64String;
      const downloadLink = document.createElement('a');
      document.body.appendChild(downloadLink);
      downloadLink.href = finalContent;
      downloadLink.download = name;
      downloadLink.click();
      document.body.removeChild(downloadLink);
    }

    getSysdate() {
      let today = new Date();
      let dd = String(today.getDate()).padStart(2, '0');
      let mm = String(today.getMonth() + 1).padStart(2, '0');
      let yyyy = today.getFullYear();
      today = yyyy + '-' + mm + '-' + dd;
      return today;
    }

    getSysDateCroptime() {
      let currentDate = new Date();
      let isoString = currentDate.toISOString().split('T')[0];
      return isoString;
    }

    /**
     * Reorder Smart Search filter suggestions bar
     * Manipulates DOM to arrange filters in desired order
     * Call this after Smart Search component is rendered
     * @param {Array<string>} desiredOrder - Array of filter keys in desired order
     */
    loadSmartSearch(desiredOrder = ["RequestTypeFilter", "StatusFilter", "DateRangeFilter"]) {
      setTimeout(() => {
        const ul = document.getElementById("freq_smartsearch-suggestions-bar");
        if (!ul) return;
        
        const items = Array.from(ul.querySelectorAll("li"));
        
        // Sort items according to desired order
        items.sort((a, b) => 
          desiredOrder.indexOf(a.getAttribute("data-key")) - 
          desiredOrder.indexOf(b.getAttribute("data-key"))
        );
       
        // Remove all current <li>s and append back in sorted order
        items.forEach(item => ul.removeChild(item));
        items.forEach(item => ul.appendChild(item));
       
        // Update aria-rowindex attributes
        items.forEach((item, idx) => item.setAttribute("aria-rowindex", idx + 1));
      }, 500);
    }

    /**
     * Update Smart Search placeholder text
     * Uses MutationObserver to handle dynamic DOM updates
     * @param {string} placeholderText - Custom placeholder text
     */
    updateSmartSearchPlaceHolder(placeholderText = "Request Number") {
      const updatePlaceholder = () => {
        const inputEl = document.querySelector(
          ".oj-sp-smart-search-bar-input-text-container input"
        );

        if (inputEl) {
          inputEl.setAttribute("placeholder", placeholderText);
          return true;
        }
        return false;
      };

      // Try immediate update
      if (updatePlaceholder()) {
        return;
      }

      // Watch for DOM changes
      const observer = new MutationObserver(() => {
        if (updatePlaceholder()) {
          observer.disconnect();
        }
      });

      observer.observe(document.body, {
        childList: true,
        subtree: true
      });

      // Safety timeout - stop watching after 5 seconds
      setTimeout(() => observer.disconnect(), 5000);
    }


    /**
     * Clear all Smart Search filter chips recursively
     * Removes all active filter chips from the Smart Search component
     */
    clearSmartSearch() {
      const chip = document.querySelector('.oj-sp-filter-chip-close-anchor-invisible');
      
      if (chip) {
        chip.click();
        
        // Recursively clear remaining chips after a short delay
        setTimeout(() => {
          this.clearSmartSearch();
        }, 100);
      }
    }

    /**
     * Clear all Smart Search filter chips (batch mode)
     * Removes all active filter chips with staggered timing
     * Alternative to recursive clearSmartSearch for better performance
     */
clearAllSmartSearchChips() {
  // Get all close buttons inside first container
  const chips = document.querySelectorAll(
    '#freq_smartsearch-search-bar .oj-sp-filter-chip-close-anchor-invisible'
  );
  // Get all close buttons inside second container
  const chip2 = document.querySelectorAll(
    '#freq_smartsearch-applied-filters .oj-sp-filter-chip-close-anchor-invisible'
  );
  const allChips = [...chips, ...chip2];
  allChips.forEach((chip, index) => {
    setTimeout(() => {
      try {
        chip.click();
      } catch (e) {
        console.warn("Failed to remove chip:", e);
      }
    }, index * 100);
  });
}




// end
  }

  return AppModule;
});
```

