<script setup lang="ts">
import { reactive } from "vue";
// @ts-ignore (防止ts报错找不到模块)
import printJS from "print-js";
import { getPrintDetailApi } from "@/api/chipfrom";

// 定义数据结构 (包含头部信息和列表数据)
const printData = reactive({
  // --- 头部信息 ---
  project: "",
  contractor: "",
  structure: "",
  supplier: "",
  prepared_by: "",
  checked_by: "",
  witnessed_by: "",
  cube_size: "",
  grade: "",
  cement: "",
  fine_aggregate: "",
  coarse_aggregate: "",
  admixture: "",
  wc_ratio: "", // 需要后端支持
  design_mix: "", // 需要后端支持
  date_received: "", // 需要后端支持

  // --- 列表数据 (来自 chip_test_data 表) ---
  items: [] as any[]
});

// 暴露给父组件的方法
const startPrint = async (id: number) => {
  try {
    // 1. 调用接口获取完整数据 (主表 + 子表)
    const res = await getPrintDetailApi(id);

    // 2. 将返回的数据赋值给响应式对象
    // 注意：假设后端直接返回数据对象。如果后端包了一层 code/data，请改为 res.data
    Object.assign(printData, res);

    // 3. 延迟执行打印，确保数据已渲染到 DOM 中
    setTimeout(() => {
      printJS({
        printable: "print-template-box", // 指向下面的 HTML ID
        type: "html",
        scanStyles: false, // 禁用自动样式扫描，使用自定义 cssString
        style: cssString // 使用下方的样式
      });
    }, 500);
  } catch (error) {
    console.error("获取打印数据失败:", error);
    // 这里可以使用 ElMessage，但为了解耦先用 alert 或者 console
    alert("打印数据加载失败，请检查网络或后端接口");
  }
};

// 暴露方法，必须写！
defineExpose({ startPrint });

// --- 打印专用样式 ---
const cssString = `
  @page { size: A4; margin: 10mm; }
  body { font-family: "Times New Roman", serif; color: #000; -webkit-print-color-adjust: exact; }
  .container { width: 100%; position: relative; }
  
  h2 { text-align: center; font-size: 16px; margin: 0; padding-bottom: 5px; text-transform: uppercase; }
  .sub-title { text-align: center; font-size: 12px; margin-bottom: 20px; }

  table { width: 100%; border-collapse: collapse; font-size: 11px; margin-bottom: 10px; table-layout: fixed; }
  td, th { border: 1px solid #000; padding: 4px 6px; vertical-align: middle; word-wrap: break-word; }
  
  .header-table .label { background-color: #f0f0f0; font-weight: bold; width: 130px; }
  .list-table th { background-color: #eee; text-align: center; font-weight: bold; height: 30px; }
  .list-table td { text-align: center; height: 25px; }

  .footer-table { margin-top: 20px; border: none !important; }
  .footer-table td { border: 1px solid #000; height: 40px; vertical-align: bottom; }
  
  .watermark {
    position: absolute; top: 35%; left: 20%;
    font-size: 90px; color: rgba(255, 0, 0, 0.15);
    transform: rotate(-30deg); z-index: -1; pointer-events: none;
  }
`;
</script>

<template>
  <div style="display: none">
    <div id="print-template-box" class="container">
      <h2>Concrete Compressive Strength Test Report</h2>
      <div class="sub-title">(BS EN 12390 - PART 3)</div>

      <table class="header-table">
        <tr>
          <td class="label">Project</td>
          <td colspan="3">{{ printData.project }}</td>
        </tr>
        <tr>
          <td class="label">Contractor</td>
          <td colspan="3">{{ printData.contractor }}</td>
        </tr>
        <tr>
          <td class="label">Structure</td>
          <td colspan="3">{{ printData.structure }}</td>
        </tr>
        <tr>
          <td class="label">Supplier</td>
          <td>{{ printData.supplier }}</td>
          <td class="label">Prepared By</td>
          <td>{{ printData.prepared_by }}</td>
        </tr>
        <tr>
          <td class="label">Nominal Size</td>
          <td>{{ printData.cube_size }}</td>
          <td class="label">Grade</td>
          <td>{{ printData.grade }}</td>
        </tr>
        <tr>
          <td class="label">Cement</td>
          <td>{{ printData.cement }}</td>
          <td class="label">Admixture</td>
          <td>{{ printData.admixture }}</td>
        </tr>
        <tr>
          <td class="label">Fine Aggregate</td>
          <td>{{ printData.fine_aggregate }}</td>
          <td class="label">Coarse Aggregate</td>
          <td>{{ printData.coarse_aggregate }}</td>
        </tr>
      </table>

      <table class="list-table">
        <thead>
          <tr>
            <th>Cust Ref</th>
            <th>Date Cast</th>
            <th>Age,days</th>
            <th>Length, (mm)</th>
            <th>Width, (mm)</th>
            <th>Height, (mm)</th>
            <th>M,(kg)</th>
            <th>Density</th>
            <th>Load (kN)</th>
            <th>Strength</th>
            <th>Mode of Failure</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(item, index) in printData.items" :key="index">
            <td>{{ item.cust_ref }}</td>
            <td>{{ item.date_cast }}</td>
            <td>{{ item.age_days }}</td>
            <td>{{ item.length_mm }}</td>
            <td>{{ item.width_mm }}</td>
            <td>{{ item.height_mm }}</td>
            <td>{{ item.mass_kg }}</td>
            <td>{{ item.density }}</td>
            <td>{{ item.load_kn }}</td>
            <td>{{ item.strength }}</td>
            <td>{{ item.mode_failure }}</td>
          </tr>
          <tr
            v-for="n in Math.max(0, 6 - printData.items.length)"
            :key="'empty-' + n"
          >
            <td>&nbsp;</td>
            <td />
            <td />
            <td />
            <td />
            <td />
            <td />
            <td />
            <td />
            <td />
            <td />
          </tr>
        </tbody>
      </table>

      <table class="footer-table">
        <tr>
          <td style="width: 15%">Tested by:</td>
          <td style="width: 35%">{{ printData.prepared_by }}</td>
          <td style="width: 15%">Checked by:</td>
          <td style="width: 35%">{{ printData.checked_by }}</td>
        </tr>
        <tr>
          <td>Date:</td>
          <td />
          <td>Date:</td>
          <td />
        </tr>
        <tr>
          <td>Witnessed by:</td>
          <td colspan="3">{{ printData.witnessed_by }}</td>
        </tr>
      </table>
    </div>
  </div>
</template>
