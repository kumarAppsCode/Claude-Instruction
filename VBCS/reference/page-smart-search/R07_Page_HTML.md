# R07 – Smart Search page HTML

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Page · **Configured at:** Page → HTML · **Technology:** VBCS / Fusion VBS (Oracle JET)

## Structure
`oj-sp-smart-search-page` → search slot (smart search, Search / Reset / Refresh / Export / Create buttons) → `oj-table` (`data="[[ $variables.adpSearch ]]"`, row template with action icons, status templates, date / number templates) → `oj-toolbar` pagination (Prev, text, Next) → dialogs (`errorDialog`, `aboutDialog`, `pendingDialog`, `deleteDialog`, `loadingDialog`, `cancelDialog`, `downloadProgressDialog`) → `oj-c-drawer-popup` advanced search form.

## Rules
- No document tags; container `div` structure only.
- Each dialog has Ok and Cancel buttons wired to **separate** chains (MAIN §7.2).
- Prev disabled when `in_offset === '0'` (string) – the Prev chain must therefore store `in_offset` as a **string** (see R08).
- Next disabled when `vHasMoreRecords === false`.
- Status templates use `bind-if` on `status_code`.

## Per-application change
Columns and cell templates, row action icons and their conditions, filter fields in the drawer, dialog texts, page title.

## Known observations
- Delete button is commented out in this sample (no delete concept in that app); the delete dialog and chains still exist (R10).
- Duplicate `preBtn` / `nxtBtn` ids exist in the commented-out alternative toolbar block – keep only one.

## Code (SAMPLE, as uploaded)
**Source file:** `3_PageHtml.html`

```html
<style>
  .oj-sp-header-general-overview-header-strip {
    display: none;
  }

  .oj-ux-ico-overflow-h:before {
    content: '\f62e';
    display: none !important;
  }
</style>

<div id="sampleDemo1" class="demo-padding demo-container">
  <div id="componentDemoContent1" style="width: 1px; min-width: 100%;">
    <div id="mainContent1">
      <oj-sp-smart-search-page id="oj_exssp1" page-title="Invoice Management">

        <!--Search Section -->
        <oj-flex slot="search" class="oj-sm-padding-2x" style="align-items: center;">
          <div class="oj-flex oj-sm-flex-wrap-nowrap oj-sm-justify-content-space-between"
            style="width: 100%; align-items: flex-start; padding: 0 1rem;">
            <div style="flex: 1; margin-right: 1rem;">
              <oj-sp-smart-search filter-criterion="{{ $variables.filterCriterion }}"
                search-config="[[ $variables.searchConfiguration.provider ]]"
                search-context="[[ $variables.searchContext ]]" id="freq_smartsearch" ask-hint="Search">
              </oj-sp-smart-search>
            </div>
            <div style="display: flex; gap: 0.25rem; margin-left: 1rem; margin-top: 1px; flex-wrap: wrap;">
              <!--Search  -->
              <oj-button style="margin:0.125rem;" chroming="outlined" class="oj-button-md" label="Search" id="searchBtn"
                on-oj-action="[[$listeners.searchBtnAction]]">
                <span slot="startIcon" class="oj-ux-ico-search" style="color: white;"></span>
              </oj-button>
              <!--Reset  -->
              <oj-button style="margin:0.125rem;" chroming="outlined" class="oj-button-md" label="Reset" id="resetBtn"
                on-oj-action="[[$listeners.resetBtnAction]]">
                <img slot="startIcon" :src="[[ $application.path + 'resources/images/rotate.png' ]]" width="21" height="21"
                style="filter: brightness(0) invert(1);" />
              </oj-button>
              <!--Refresh  -->
              <oj-button style="margin:0.125rem;" label="Refresh" chroming="outlined" id="refreshBtn"
                on-oj-action="[[$listeners.refreshBtnAction]]">
                <span slot="startIcon" class="oj-ux-ico-refresh" style="color: white;"></span>
              </oj-button>
              <!--Export  -->
              <oj-button style="margin:0.125rem;" label="Export" chroming="outlined" id="exportBtn"
                on-oj-action="[[$listeners.exportBtnAction]]">
               <img slot="startIcon" width="21" height="21" :src="[[ $application.path + 'resources/images/excel.png' ]] " style="filter: brightness(0) invert(1);"/>
              </oj-button>
              <!-- <oj-bind-if test="[[ $application.variables.isSupplier ]]">
    <oj-button style="margin:0.125rem;" label="Export" chroming="outlined" id="exportBtnSup"
      on-oj-action="[[$listeners.exportBtnAction]]">
      <span slot="startIcon" class="oj-ux-ico-export-excel-data" style="color: white;"></span>
    </oj-button>
</oj-bind-if> -->
              <!-- Create by emp /Create by admin -->
              <oj-button style="margin:0.125rem;" chroming="outlined" class="oj-button-md" label="Create"
                id="adminCreateBtn" on-oj-action="[[$listeners.adminCreateBtnAction]]">
                <span slot="startIcon" class="oj-ux-ico-plus" style="color: white;"></span>
              </oj-button>
              <!-- Create -->
              <!-- <oj-button style="margin:0.125rem;" chroming="outlined" class="oj-button-md" label="Supplier Create"
        id="suppCreateBtn" on-oj-action="[[$listeners.suppCreateBtnAction]]">
        <span slot="startIcon" class="oj-ux-ico-plus" style="color: white;"></span>
      </oj-button> -->
            </div>
          </div>
        </oj-flex>

        <!--Table Section -->
        <div id="sampleDemo" class="demo-padding demo-container">
          <div id="componentDemoContent" style="width: 1px; min-width: 100%;">
            <div id="searchMainContent">
              <!-- <div class="oj-flex oj-sm-flex-wrap-nowrap oj-sm-justify-content-space-between" style="width: 100%; align-items: flex-start; padding: 0 1rem;">
  <div style="flex: 1; margin-right: 1rem;">
  </div>
  <div style="display: flex; gap: 0.25rem; margin-left: 1rem; margin-top: 1px; flex-wrap: wrap;">
  </div>
</div> -->
              <div class="oj-flex">
                <!-- Invoice Table -->
                <oj-table scroll-policy="loadMoreOnScroll" class="oj-sm-width-full oj-bg-body" display="grid"
                  horizontal-grid-visible="enabled" vertical-grid-visible="enabled" selection-mode.row="single"
                  display="grid"
                  selection-mode.column="single" id="invoiceTable" data="[[ $variables.adpSearch ]]"
                  columns="{{ $constants.columnNameAdmin }}">

                  <!-- Template Slots -->
                  <template slot="actions">
                    <div style="display: flex; gap: 4px;" class="oj-helper-justify-content-center">
                      <!--Edit  -->
                      <oj-button display="icons" chroming="borderless" id="editBtn" style="height:20px !important;"
                        on-oj-action="[[$listeners.editBtnAction]]">
                        <span slot="startIcon" class="oj-ux-ico-edit" style="color: black;"></span>
                      </oj-button>
                      <!--Delete  -->
                    <!-- no delete concept -->
                      <!-- Delete Button Enable (for DRA or WR status) -->
                      <!-- <oj-bind-if test='[[ $current.row.status_code === "DRA" || $current.row.status_code === "WR" ]]'>
                        <oj-button display="icons" chroming="borderless" id="deleteBtn" style="height:20px !important;"
                          on-oj-action="[[$listeners.deleteBtnAction]]">
                          <span slot="startIcon" class="oj-ux-ico-trash" style="color: red;"></span>
                        </oj-button>
                      </oj-bind-if> -->
                      <!-- Delete Button Disable (for all other statuses) -->
                      <!-- <oj-bind-if test='[[ $current.row.status_code !== "DRA" && $current.row.status_code !== "WR" ]]'>
                        <oj-button display="icons" chroming="borderless" id="deleteBtn1" disabled="true"
                          style="height:20px !important;">
                          <span slot="startIcon" class="oj-ux-ico-trash" style="color: grey;"></span>
                        </oj-button>
                      </oj-bind-if> -->
                    <!-- no delete concept -->
                      <!--  -->
                      <oj-button display="icons" chroming="borderless" id="appHisBtn" style="height:20px !important;"
                        on-oj-action="[[$listeners.appHisBtnAction]]">
                        <span slot="startIcon" class="oj-ux-ico-users-key" style="color: black;"></span>
                      </oj-button>

                      <oj-bind-if test='[[ $current.row.status_code !== "APR" && $current.row.status_code !== "DRA" ]]'>
                        <oj-button display="icons" chroming="borderless" id="cancelId" style="height:20px !important;"
                          on-oj-action="[[$listeners.cancelIdAction]]">
                          <span slot="startIcon" class="oj-ux-ico-chart-axis-x"></span>
                        </oj-button>
                      </oj-bind-if>

                      <oj-bind-if test='[[ $current.row.status_code === "APR" || $current.row.status_code === "DRA" ]]'>
                        <oj-button display="icons" chroming="borderless" id="cancelId2" disabled="true"
                          style="height:20px !important;" on-oj-action="[[$listeners.cancelId2Action]]">
                          <span slot="startIcon" class="oj-ux-ico-chart-axis-x"></span>
                        </oj-button>
                      </oj-bind-if>

                      <oj-button display="icons" chroming="borderless" id="download" style="height:20px !important;"
                        on-oj-action="[[$listeners.downloadAction]]">
                        <span slot="startIcon" class="oj-ux-ico-file-pdf" style="color: red;"></span>
                      </oj-button>
                    </div>
                  </template>

                  <template slot="invoice_header_id">
                    <oj-input-text readonly="true" value="[[ $current.data ]]"></oj-input-text>
                  </template>

                  <template slot="cic_request_no">
                    <oj-input-text readonly="true" value="[[ $current.data ]]"></oj-input-text>
                  </template>

                  <template slot="request_date">
                    <oj-input-date value="[[$current.data]]" readonly="true"
                      converter='{"type": "datetime", "options": {"pattern":"dd-MMM-yyyy"}}'>
                    </oj-input-date>
                  </template>

                  <template slot="fpa_no">
                    <a style="font-size: 13px;font-weight: bold;" on-click="[[$listeners.hyperlinkClick2]]"><oj-bind-text value="[[ $current.data ]]"></oj-bind-text></a>
                    <!-- <oj-input-text readonly="true" value="[[ $current.data ]]"></oj-input-text> -->
                  </template>

                  <template slot="invoice_status">
                    <oj-input-text readonly="true" value="[[ $current.data ]]"></oj-input-text>
                  </template>
                  <!-- Pending with template -->
                  <template slot="pending_with_template">
                    <div style="text-align:center;">
                      <oj-bind-if
                        test='[[ $current.row.status_code==="PEN" || $current.row.status_code==="RIA"|| $current.row.status_code==="RIM"|| $current.row.status_code==="RPA"]]'>
                        <span class="oj-flex-item oj-sm-12 oj-md-1 oj-ux-ico-progress-list-pending"
                            style="margin:2px ;font-size:18px; width:80px; height:18px; margin-right:15px;"
                            id="pendingid" on-click="[[$listeners.pendingidClick]]"
                            ></span>
                      </oj-bind-if>
                    </div>
                  </template>

                  <template slot="badge1">
                    <oj-bind-if test='[[ $current.row.status_code === "APR" || $current.row.status_code === "CMPL"]]'>
                      <oj-bind-text style="font-size: 12px;color: green;font-weight: bold;">Approved</oj-bind-text>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "DRA" ]]'>
                      <oj-bind-text style="font-size: 12px;color: black;font-weight: bold;">Draft</oj-bind-text>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "PEN" ]]'>
                      <oj-bind-text style="font-size: 12px;color: #ff8c00;font-weight: bold;">Pending</oj-bind-text>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "REJ" ]]'>
                      <oj-bind-text style="font-size: 12px;color: red;font-weight: bold;">Rejected</oj-bind-text>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "RIA" ]]'>
                      <oj-bind-text style="font-size: 12px;color: #57139c;font-weight: bold;">Returned to Creator for Information
                      </oj-bind-text>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "RIM" ]]'>
                      <oj-bind-text style="font-size: 12px;color: #7d3807;font-weight: bold;">Returned to Creator for Information
                      </oj-bind-text>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "RPA" ]]'>
                      <oj-bind-text style="font-size: 12px;color: #570566;font-weight: bold;">Approver More Information
                      </oj-bind-text>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "CAN" ]]'>
                      <oj-bind-text style="font-size: 12px;color: #660544;font-weight: bold;">Cancelled</oj-bind-text>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "WRW" || $current.row.status_code === "WR" ]]'>
                      <oj-bind-text style="font-size: 12px;color: #7a5705;font-weight: bold;">Withdrawn</oj-bind-text>
                    </oj-bind-if>
                  </template>

                  <template slot="badge">
                    <oj-bind-if test='[[ $current.row.status_code === "APR" || $current.row.status_code === "CMPL"]]'>
                        <span style="font-size: 12px; color: green; font-weight: bold;">Approved</span>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "DRA" ]]'>
                        <span style="font-size: 12px; color: black; font-weight: bold;">Draft</span>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "PEN" ]]'>
                        <span style="font-size: 12px; color: #ff8c00; font-weight: bold;">Pending</span>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "REJ" ]]'>
                        <span style="font-size: 12px; color: red; font-weight: bold;">Rejected</span>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "RIA" ]]'>
                        <span style="font-size: 12px; color: #57139c; font-weight: bold;">Returned to Creator for Information</span>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "RIM" ]]'>
                         <span style="font-size: 12px; color: #57139c; font-weight: bold;">Returned to Creator for Information</span>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "RPA" ]]'>
                        <span style="font-size: 12px; color: #7d3807; font-weight: bold;">Approver More Information</span>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "CAN" ]]'>
                        <span style="font-size: 12px; color: #660544; font-weight: bold;">Cancelled</span>
                    </oj-bind-if>
                    <oj-bind-if test='[[ $current.row.status_code === "WRW" || $current.row.status_code === "WR" ]]'>
                        <span style="font-size: 12px; color: #7a5705; font-weight: bold;">Withdrawn</span>
                    </oj-bind-if>
                  </template>

                  <!-- About Popup Template -->
                  <template slot="about">
                    <div style="display: flex; gap: 4px;" class="oj-helper-justify-content-center">
                      <div
                        class="oj-flex oj-sm-flex-items-initial oj-sm-justify-content-center oj-sm-align-items-center">
                        <span class="oj-flex-item oj-sm-12 oj-md-1 oj-ux-ico-information"
                          style="margin:2px ;font-size:20px; width:80px; height:20px; margin-right:15px;"
                          on-click="[[$listeners.iconClick]]" id="abtid"></span>
                      </div>
                      <!-- <oj-button display="icons" chroming="borderless" id="hisBtn" style="height:20px !important;"
                        on-oj-action="[[$listeners.hisBtnAction]]">
                        <span slot="startIcon" class="oj-ux-ico-clock-history" style="color: black;"></span>
                      </oj-button> -->
                    </div>
                  </template>

                  <template slot="last_updated_by">
                    <oj-input-text readonly="true" value="[[ $current.data ]]"></oj-input-text>
                  </template>

                  <template slot="date">
                    <oj-input-date value="[[$current.data]]" readonly="true"
                      converter='{"type": "datetime", "options": {"pattern":"dd-MMM-yyyy"}}'>
                    </oj-input-date>
                  </template>

                  <template slot="invoice_total_amount">
                      <oj-input-number
                      converter='[[ new $imports.ojConverterNumber.IntlNumberConverter({"minimumFractionDigits":3,"useGrouping":false}) ]]'
                      value="{{ $current.data }}" style="font-size: 12px !important; " readonly="true">
                      </oj-input-number>
                  </template>

                  <template slot="net_payable_amount">
                      <oj-input-number
                      converter='[[ new $imports.ojConverterNumber.IntlNumberConverter({"minimumFractionDigits":3,"useGrouping":false}) ]]'
                      value="{{ $current.data }}" style="font-size: 12px !important; " readonly="true">
                      </oj-input-number>
                  </template>

                <template slot="integration_status">
                  <oj-bind-if test='[[ ($current.row.integration_status === "ERROR" || $current.row.integration_status === "Error")?true:false ]]'>
                        <a style="font-size: 12px;color: red;font-weight: bold;"
                          on-click="[[$listeners.hyperlinkClick]]">Error</a>
                        <!-- <oj-button class="oj-button-full-width" chroming="borderless">
                        <span slot="startIcon" class="oj-ux-ico-log"></span>
                        </oj-button>   -->
                  </oj-bind-if>  
                    <oj-bind-if test='[[ ($current.row.integration_status === "Success" || $current.row.integration_status === "AP_INVOICE_CREATED" || $current.row.integration_status === "AP Invoice Created")?true:false ]]'>
                      <!-- <oj-bind-text style="font-size: 12px;color: green;font-weight: bold;">Success</oj-bind-text> -->
                        <span style="font-size: 12px; color: green; font-weight: bold;">Success</span>
                       <!-- <oj-bind-text style="font-size: 12px;color: green;font-weight: bold;">Success</oj-bind-text> -->
                    </oj-bind-if> 
                </template>
                <!--  -->
                  <template slot="ppaid_date">
                    <oj-input-date value="[[$current.data]]" readonly="true"
                      converter='{"type": "datetime", "options": {"pattern":"dd-MMM-yyyy"}}'>
                    </oj-input-date>
                  </template>
                <!--payment_status  -->
                  <template slot="ppayment_status">
                    <oj-bind-if test='[[ $current.row.payment_status === "-" ]]'>
                        <oj-button display="icons" chroming="borderless" id="sync" style="height:20px !important;"
                          on-oj-action="[[$listeners.syncAction]]">
                           <span slot="startIcon" class="oj-ux-ico-sync" style="color: blue;"></span>
                        </oj-button>
                    </oj-bind-if>  
                    <oj-bind-if test='[[ $current.row.payment_status !== "-" ]]'>
                       <oj-highlight-text style="font-size: 12px;font-weight: bold;" text="[[ $current.data ]]"
                         match-text="Highlight"></oj-highlight-text>
                    </oj-bind-if> 
                  </template>
                <!--payment_reference_number  -->
                  <template slot="ppayment_reference_number">
                       <oj-highlight-text style="font-size: 12px;font-weight: bold;" text="[[ $current.data ]]"
                         match-text="Highlight"></oj-highlight-text>
                  </template>
                <!-- document_collection_status -->
                  <template slot="document_collection_status">
                       <oj-highlight-text style="font-size: 12px;font-weight: bold;" text="[[ $current.data ]]"
                         match-text="Highlight"></oj-highlight-text>
                  </template>


                </oj-table>
              </div>
            </div>
          </div>
        </div>
        <!-- Pagination Section -->
        <div class="oj-flex oj-sm-justify-content-center" style="background-color:white;">
          <oj-toolbar chroming="solid" class="oj-flex-item oj-sm-flex-initial">
            <!-- Prev button -->
            <oj-button label="Prev" chroming="outlined" id="preBtn"
              disabled="[[ $variables.searchObj.in_offset === undefined || $variables.searchObj.in_offset === '0' ]]"
              on-oj-action="[[$listeners.preBtnAction]]">
              <span slot="startIcon" class="oj-ux-ico-back"></span>
            </oj-button>
            <!-- Row value Display -->
            <div style="display: flex; align-items: center; width: fit-content; min-width: 120px; max-width: 200px;">
              <oj-input-text value="{{ $variables.paginationDisplay }}" readonly="true" class="pagination-text-area"
                style="   width: 100%;   height: 32px;   text-align: center;   border: 1px solid #d4d4d4;   border-radius: 4px;   background-color: #f8f9fa;   font-size: 14px;   font-weight: 500;   color: #495057;   padding: 5px 12px;   outline: 1px light #999999;   box-sizing: border-box;   overflow: hidden;   white-space: nowrap;   flex: none; "
                id="text001" aria-label="text001">
              </oj-input-text>
            </div>
            <!-- Next Button -->
            <oj-button label="Next" chroming="outlined" id="nxtBtn"
              disabled="[[ $variables.vHasMoreRecords === false ]]" on-oj-action="[[$listeners.nxtBtnAction]]">
              <span slot="endIcon" class="oj-ux-ico-forward-next"></span>
            </oj-button>
          </oj-toolbar>
        </div>


	


        <!-- Pagination Section -->
        <!-- <div class="oj-flex oj-sm-justify-content-center" style="background-color:white; margin-top: 1rem;">
  <oj-button label="Prev" chroming="borderless" id="preBtn"
    disabled="[[ $variables.searchObj.in_offset === undefined || $variables.searchObj.in_offset === '0' ]]"
    on-oj-action="[[$listeners.preBtnAction]]">
    <span slot="startIcon" class="oj-ux-ico-back"></span>
  </oj-button>
  <div style="display: flex; align-items: center; gap: 5px; color: #666; font-size: 12px;" class="oj-bg-body">
    <oj-bind-text value="[[ $variables.paginationDisplay ]]"></oj-bind-text>
  </div>
  <oj-button label="Next" chroming="borderless" id="nxtBtn"
    disabled="[[ $variables.vHasMoreRecords === false ]]" on-oj-action="[[$listeners.nxtBtnAction]]">
    <span slot="endIcon" class="oj-ux-ico-forward-next"></span>
  </oj-button>
</div> -->

        <!--  -->
      </oj-sp-smart-search-page>
    </div>
  </div>
</div>

<!-- DETAIL INFORMATION DIALOG -->
<oj-dialog style="width: 450px; height: 280px;" dialog-title="Error Information" id="errorDialog"
  cancel-behavior="icon" drag-affordance="title-bar" resize-behavior="resizable">
  <!-- <oj-validation-group id="errorLog"> -->
    <oj-form-layout label-edge="top" direction="column" class="" columns="1" colspan-wrap="wrap"
      user-assistance-density="compact">
      <oj-text-area style="width: 350px; height: 100px;" rows="8" id="detailTextArea" value="{{ $variables.clobMessage }}" max-rows="8"
        resize-behavior="both" class="">
      </oj-text-area>
    </oj-form-layout>
  <!-- </oj-validation-group> -->
      <oj-validation-group slot="footer" style="display:flex; justify-content:flex-end;">
        <oj-button chroming="outlined" id="detailCloseBtn" on-oj-action="[[$listeners.detailCloseBtnAction]]">Close</oj-button>
      </oj-validation-group>
</oj-dialog>

<!-- About Dialog -->

<!-- About Dialog with Compact Spacing -->
<oj-dialog dialog-title="About" id="aboutDialog" cancel-behavior="icon" position.at.vertical="top"
  position.my.vertical="top" style="width: 450px; max-height: 75vh;">
  <div slot="body">
    <div class="oj-flex">
      <div class="oj-flex-item oj-sm-12 oj-md-12">
        <oj-form-layout label-edge='start' label-width="40%" class="compact-dialog-form">

          <oj-input-text label-hint="Created By" value="{{ $variables.about.created_by }}" disabled="true">
          </oj-input-text>

          <oj-input-date label-hint="Creation Date"
            converter='{"type": "datetime", "options": {"pattern":"dd-MMM-yyyy"}}'
            value="{{ $variables.about.created_date }}" disabled="true">
          </oj-input-date>

          <oj-input-text label-hint="Last Updated By" value="{{ $variables.about.last_updated_by }}" disabled="true">
          </oj-input-text>

          <oj-input-date label-hint="Last Updated Date"
            converter='{"type": "datetime", "options": {"pattern":"dd-MMM-yyyy"}}'
            value="{{ $variables.about.last_updated_date }}" disabled="true">
          </oj-input-date>

          <oj-input-text label-hint="Last Login By" value="{{ $variables.about.last_updated_login }}" disabled="true">
          </oj-input-text>

        </oj-form-layout>
      </div>
    </div>
  </div>
  <div slot="footer">
    <oj-button id="aboutOkBtn" chroming="solid" on-oj-action="[[$listeners.aboutOkBtnAction]]">
      OK
    </oj-button>
  </div>
</oj-dialog>
<!--  -->
<!-- Pending With Dilaog -->
<oj-dialog dialog-title="Pending With"
  style="height: 307.4px; width: 500px; overflow: hidden; display: block; inset: 14px auto auto 518px; position: absolute;"
  id="pendingDialog" cancel-behavior="icon" resize-behavior="resizable" position.my.vertical="top"
  position.at.vertical="top">
  <br>
  <div style="white-space: pre-line;">
    <oj-bind-text value="[[ $variables.clobMessage ]]"></oj-bind-text>
  </div>
  <div slot="footer">
    <oj-button chroming="solid" id="pendingBtnOk" on-oj-action="[[$listeners.pendingBtnOkAction]]">
      <span><oj-bind-text value="Ok"></oj-bind-text></span>
    </oj-button>
  </div>
</oj-dialog>
<!--Delete  -->
<oj-dialog dialog-title="Delete" id="deleteDialog" cancel-behavior="icon" modality="modeless"
  drag-affordance="title-bar" resize-behavior="resizable" position.at.vertical="top" position.my.vertical="top"
  class="">
  <div slot="body">
    <h6 id="deletehid" style="font-size:medium; font-weight: bold;">Are you sure you want to delete?</h6>
  </div>
  <div slot="footer">
    <oj-button id="deleteBtnOk" chroming="solid" on-oj-action="[[$listeners.deleteBtnOkAction]]">Yes</oj-button>
    <oj-button id="deleteBtnCancel" chroming="solid" display="label" class=""
      on-oj-action="[[$listeners.deleteBtnCancelAction]]">No</oj-button>
  </div>
</oj-dialog>
<!-- Progression bar -->
<oj-dialog dialog-title="Please wait..." id="loadingDialog" class="wd200" cancel-behavior="icon"
  drag-affordance="title-bar" position.at.vertical="top" position.my.vertical="top">
  <div slot="body">
    <div style="text-align: center;">
      <oj-progress-bar value="-1" style="margin-top: 20px;"></oj-progress-bar>
      <p style="margin-top: 10px;">Loading...</p>
    </div>
  </div>
</oj-dialog>
<!--Search Popup  -->
<oj-c-drawer-popup style="width:850px" close-gesture="none" edge="end" id="popupSearch"
  opened="{{ $variables.searchPopup }}">
  <!--  -->
  <!-- width="15px" height="15px"   -->
  <div style="display: flex; align-items: center;">
    <!-- <oj-button 
      chroming="outlined" style="margin-right: 10px;margin-top:3px;" on-oj-action="[[$listeners.buttonAction]]">
        <span style="color: white;" class="oj-ux-ico-arrow-inline-left"></span>
      </oj-button> -->
    <h1 style="color: black;font-size: larger;font-weight: bold;margin-left: 22px;" title="Template" class="h1">
      <oj-bind-text value="Search"></oj-bind-text>
    </h1>
  </div>
  <!--  -->
  <br>
  <oj-form-layout style="margin-bottom: 9px;" label-edge="start" direction="row" user-assistance-density="compact"
    class="oj-applayout-content" id="searchform1" columns="1" label-width="40%">
    <!--From Date  -->
    <oj-input-date style="width:16rem" label-hint="From Date" placeholder="From Date"
      converter='{"type": "datetime", "options": {"pattern":"dd-MMM-yyyy"}}' id="fidfromdate"
      value="{{ $variables.searchObj.p_from_request_date }}">
    </oj-input-date>
    <!--To Date  -->
    <oj-input-date style="width:16rem" label-hint="To Date" value="{{ $variables.searchObj.p_to_request_date }}"
      placeholder="To  Date" converter='{"type": "datetime", "options": {"pattern":"dd-MMM-yyyy"}}' id="toiddate">
    </oj-input-date>
    <!--Invoice From Date  -->
    <oj-input-date style="width:16rem" value="{{ $variables.searchObj.p_from_invoice_date }}"
      label-hint="Invoice From Date" placeholder="Invoice From Date"
      converter='{"type": "datetime", "options": {"pattern":"dd-MMM-yyyy"}}' id="finvfromdate">
    </oj-input-date>
    <!--Invoice To Date  -->
    <oj-input-date style="width:16rem" value="{{ $variables.searchObj.p_to_invoice_date }}" label-hint="Invoice To Date"
      placeholder="Invoice To Date" converter='{"type": "datetime", "options": {"pattern":"dd-MMM-yyyy"}}'
      id="finvttodate">
    </oj-input-date>
    <!--Stataus  -->
    <oj-select-single style="width:16rem" value="{{ $variables.searchObj.p_status_id }}"
      data="[[$variables.getPortalStatusSDP]]" item-text="lookup_value_name" id="status" label-hint="Status"
      placeholder="Status"></oj-select-single>
    <!--Invoice Status  -->
    <oj-select-single label-hint="Invoice Status" style="width:16rem" value="{{ $variables.searchObj.p_status_id}}"
      data="[[$variables.getPortalInvoiceStatusSDP]]" placeholder="Status" item-text="lookup_value_name" id="invStatus">
    </oj-select-single>
    <!--Region  -->
    <oj-select-single label-hint="Region" style="width:16rem" value="{{ $variables.searchObj.p_region }}"
      data="[[$variables.getPortalRegionListSDP]]" placeholder="Region" item-text="lookup_value_name" id="ivRegion">
    </oj-select-single>
    <!--Pending With  -->
    <oj-select-single label-hint="Pending With" style="width:16rem" value="{{ $variables.searchObj.p_pending_with}}"
      data="[[ $variables.getCicLovDocumentStatusListSDP ]]" placeholder="Pending With" id="invfull_name"
      item-text="document_collection_status">
    </oj-select-single>
    <!--Department  -->
    <oj-select-single label-hint="Department Name" style="width:16rem" id="departmentid"
      value="{{ $variables.searchObj.p_department_id}}" data="[[$variables.getCicLovDepartmentListSDP]]"
      item-text="department_name" placeholder="Department Name">
    </oj-select-single>

  </oj-form-layout>
  <!--  -->
  <!-- Search and Research Buttons -->
  <div class="oj-helper-text-align-end" style="margin-right:16px">
    <oj-button label="Search" style="height:2.3rem" id="searchBtn1" on-oj-action="[[$listeners.searchBtn1Action]]">
    </oj-button>
    <oj-button label="Reset" style="height:2.3rem" id="resetBtn1" on-oj-action="[[$listeners.resetBtn1Action]]">
    </oj-button>
    <oj-button label="Close" style="height:2.3rem" id="closeBtn" on-oj-action="[[$listeners.closeBtnAction]]">
    </oj-button>

  </div>
</oj-c-drawer-popup>
<!-- <div class="oj-flex">
  <oj-select-single label-hint="Select (Single)" class="oj-flex-item oj-sm-12 oj-md-6" id="employeeId"
    data="[[$variables.getEmployeeDetailListSDP]]" item-text="full_name"></oj-select-single>
</div>
<div class="oj-flex">
  <oj-select-single label-hint="Select (Single)" class="oj-flex-item oj-sm-12 oj-md-6"
    data="[[$variables.getPortalRegionListSDP]]" item-text="lookup_value_name"></oj-select-single>
</div> -->


<oj-dialog dialog-title="Cancel" id="cancelDialog" cancel-behavior="icon" modality="modeless"
  drag-affordance="title-bar" resize-behavior="resizable" position.at.vertical="top" position.my.vertical="top"
  class="">
  <div slot="body">
    <h6 id="deletehid" style="font-size:medium; font-weight: bold;">Are you sure you want to cancel?</h6>
  <oj-c-input-text label-hint="Comments" placeholder="Please give comment" required="true"
    value="{{ $variables.cancelCmd }}"></oj-c-input-text>
    
  </div>
  <div slot="footer">
    <oj-button id="cancelBtnOk" chroming="solid" on-oj-action="[[$listeners.cancelBtnOkAction]]"
      disabled="[[ !$variables.cancelCmd ]]">Ok</oj-button>
    <oj-button id="cancelBtnCancel" chroming="solid" display="label"
      on-oj-action="[[$listeners.cancelBtnCancelAction]]">Cancel</oj-button>
  </div>
</oj-dialog>
<!--  -->
<!-- Download Progress Dialog -->
<oj-dialog id="downloadProgressDialog" dialog-title="Download Progress" style="width: 500px; max-width: 90%;"
  cancel-behavior="none" modality="modal" opened="[[$variables.isExporting]]">

  <div slot="body">
    <!-- Download Status Header -->
    <div class="oj-flex oj-sm-flex-direction-column" style="padding: 20px;">

      <!-- Status Message -->
      <div class="oj-flex-item" style="margin-bottom: 20px;">
        <h6 class="oj-typography-subheading-sm" style="margin: 0 0 10px 0; color: #333;">
          <oj-bind-text value="[[$variables.downloadProgress.status]]"></oj-bind-text>
        </h6>
      </div>

      <!-- Progress Bar -->
      <div class="oj-flex-item" style="margin-bottom: 20px;">
        <oj-progress-bar value="[[$variables.downloadProgress.percentage]]" max="100">
        </oj-progress-bar>
      </div>

      <!-- Progress Details -->
      <div class="oj-flex-item">
        <div class="oj-flex oj-sm-flex-wrap-nowrap" style="margin-bottom: 10px;">
          <div class="oj-flex-item" style="flex: 1;">
            <span class="oj-typography-body-sm" style="color: #666;">Chunk Progress:</span>
          </div>
          <div class="oj-flex-item" style="text-align: right;">
            <span class="oj-typography-body-sm" style="font-weight: 600;">
              <oj-bind-text value="[[$variables.downloadProgress.currentChunk]]"></oj-bind-text>
              /
              <oj-bind-text value="[[$variables.downloadProgress.totalChunks]]"></oj-bind-text>
            </span>
          </div>
        </div>

        <div class="oj-flex oj-sm-flex-wrap-nowrap" style="margin-bottom: 10px;">
          <div class="oj-flex-item" style="flex: 1;">
            <span class="oj-typography-body-sm" style="color: #666;">Rows Processed:</span>
          </div>
          <div class="oj-flex-item" style="text-align: right;">
            <span class="oj-typography-body-sm" style="font-weight: 600;">
              <oj-bind-text value="[[$variables.downloadProgress.processedRows]]"></oj-bind-text>
              /
              <oj-bind-text value="[[$variables.downloadProgress.totalRows]]"></oj-bind-text>
            </span>
          </div>
        </div>

        <div class="oj-flex oj-sm-flex-wrap-nowrap">
          <div class="oj-flex-item" style="flex: 1;">
            <span class="oj-typography-body-sm" style="color: #666;">Percentage:</span>
          </div>
          <div class="oj-flex-item" style="text-align: right;">
            <span class="oj-typography-body-sm" style="font-weight: 600; color: #0572ce;">
              <oj-bind-text value="[[$variables.downloadProgress.percentage]]"></oj-bind-text>%
            </span>
          </div>
        </div>
      </div>

      <!-- Warning Message -->
      <div class="oj-flex-item"
        style="margin-top: 20px; padding: 10px; background-color: #fff3cd; border-left: 4px solid #ffc107; border-radius: 4px;">
        <div class="oj-flex oj-sm-align-items-center">
          <span class="oj-ux-ico-information" style="color: #856404; font-size: 1.2rem; margin-right: 10px;"></span>
          <span class="oj-typography-body-xs" style="color: #856404;">
            Please do not close this window or navigate away during download.
          </span>
        </div>
      </div>

    </div>
  </div>

  <div slot="footer">
    <!-- No buttons - dialog closes automatically on completion -->
  </div>
</oj-dialog>
<!-- <div class="oj-flex">
  <oj-select-single label-hint="Select (Single)" class="oj-flex-item oj-sm-12 oj-md-6"
    data="[[$variables.getCicLovDocumentStatusListSDP]]" item-text="document_collection_status"></oj-select-single>
</div> -->
```

