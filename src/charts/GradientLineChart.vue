<template>
  <div style="height: 350px; width: 100%">
    <!-- 그래디언트 라인 차트 -->
    <v-chart :option="option" style="height: 100%; width: 100%" />
  </div>
</template>

<script setup>
import { ref, watch } from "vue";
import { use } from "echarts/core";
import VChart from "vue-echarts";
import { LineChart } from "echarts/charts";
import {
  TitleComponent,
  TooltipComponent,
  GridComponent,
  LegendComponent,
} from "echarts/components";
import { CanvasRenderer } from "echarts/renderers";

use([
  LineChart,
  TitleComponent,
  TooltipComponent,
  GridComponent,
  LegendComponent,
  CanvasRenderer,
]);

const props = defineProps({
  data: {
    type: Array,
    default: () => [],
  },
  title: {
    type: String,
    default: "차량 데이터",
  },
  seriesName: {
    type: String,
    default: "데이터",
  },
  yAxisName: {
    type: String,
    default: "값",
  },
});

const option = ref({
  title: {
    text: props.title,
    textStyle: {
      color: "#333",
      fontSize: 16,
      fontWeight: "bold",
    },
  },
  tooltip: {
    trigger: "axis",
    backgroundColor: "rgba(50, 50, 50, 0.9)",
    textStyle: {
      color: "#fff",
    },
    borderColor: "#333",
    borderWidth: 1,
  },
  legend: {
    data: [props.seriesName],
    textStyle: {
      color: "#666",
    },
  },
  grid: {
    left: "3%",
    right: "3%",
    bottom: "3%",
    top: "15%",
    containLabel: true,
  },
  xAxis: {
    type: "category",
    data: [],
    boundaryGap: false,
    axisLine: {
      lineStyle: {
        color: "#ddd",
      },
    },
    axisLabel: {
      color: "#666",
    },
  },
  yAxis: {
    type: "value",
    name: props.yAxisName,
    nameTextStyle: {
      color: "#666",
    },
    axisLine: {
      lineStyle: {
        color: "#ddd",
      },
    },
    axisLabel: {
      color: "#666",
    },
    splitLine: {
      lineStyle: {
        color: "#f0f0f0",
      },
    },
  },
  series: [
    {
      name: props.seriesName,
      type: "line",
      data: [],
      smooth: 0.4,
      symbolSize: 6,
      itemStyle: {
        color: "#0084ff",
        borderColor: "#fff",
        borderWidth: 2,
      },
      lineStyle: {
        color: "#0084ff",
        width: 3,
      },
      areaStyle: {
        color: {
          type: "linear",
          x: 0,
          y: 0,
          x2: 0,
          y2: 1,
          colorStops: [
            {
              offset: 0,
              color: "rgba(0, 132, 255, 0.6)",
            },
            {
              offset: 1,
              color: "rgba(0, 132, 255, 0.1)",
            },
          ],
          global: false,
        },
      },
      emphasis: {
        itemStyle: {
          color: "#ff6b6b",
          borderColor: "#fff",
          borderWidth: 3,
        },
        lineStyle: {
          color: "#ff6b6b",
          width: 4,
        },
      },
    },
  ],
});

watch(
  () => props.data,
  (val) => {
    if (val && val.length > 0) {
      // 데이터 구조에 따라 매핑
      const hasTimestamp = val[0].timestamp !== undefined;
      const dataKey = Object.keys(val[0]).find(
        (key) =>
          key !== "timestamp" &&
          key !== "vehicleId" &&
          key !== "id" &&
          typeof val[0][key] === "number"
      );

      if (hasTimestamp) {
        option.value.xAxis.data = val.map((item) => item.timestamp);
      } else {
        option.value.xAxis.data = val.map((_, idx) => `${idx}`);
      }

      if (dataKey) {
        option.value.series[0].data = val.map((item) => item[dataKey]);
      }
    }
  },
  { immediate: true }
);
</script>
