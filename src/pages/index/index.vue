<template>
  <view class="content">
    <view class="text-area">
      <text class="title">当前城市最佳角度 {{ bestAngel }}</text>
      <uni-data-picker
        v-model="bestAngel"
        placeholder="请选择地址"
        popup-title="请选择城市"
        field="text,value,angle"
        :localdata="addressAngleData"
        @change="onchange"
      >
      </uni-data-picker>
    </view>
    <view :class="green"> 距离正南方{{ southAngel }} </view>
    <view :class="green2">
      距离最佳角度{{ Math.abs(bestAngel - transAngel) }}
    </view>
  </view>
</template>

<script setup>
import { ref, onMounted, computed } from "vue";
import { addressAngleData, cityAngleMap } from "./data.js";

const bestAngel = ref(0);
const transAngel = ref(0);

const onchange = (e) => {
  console.log(e);
  console.log(bestAngel.value);
  getAngel(e.detail.value[1]?.value);
};

const dodo = () => {
  navigator.vibrate(1000);
};

const green2 = computed(() => {
  const absolute = Math.abs(bestAngel.value - transAngel.value);
  const isOk = absolute < 10;
  if (isOk) {
    dodo();
  }

  return absolute > 10 ? "red" : "green";
});

const getAngel = (id) => {
  bestAngel.value = cityAngleMap[id];
};

// H5 设备加速度
let lastUpdateTime = 0;
const throttleTime = 800;

const start = () => {
  if (window.DeviceMotionEvent) {
    window.addEventListener("devicemotion", (event) => {
      const now = Date.now();
      if (now - lastUpdateTime < throttleTime) return;
      lastUpdateTime = now;

      const { x, y, z } = event.accelerationIncludingGravity || {};
      if (x !== null && y !== null && z !== null) {
        const angleWithHorizontal =
          (Math.acos(Math.abs(z) / Math.sqrt(x * x + y * y + z * z)) * 180) /
          Math.PI;
        transAngel.value = angleWithHorizontal;
      }
    });
  } else {
    console.warn("设备不支持 DeviceMotionEvent");
  }
};

onMounted(() => {
  start();
});
</script>

<style>
.content {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.logo {
  height: 200rpx;
  width: 200rpx;
  margin-top: 200rpx;
  margin-left: auto;
  margin-right: auto;
  margin-bottom: 50rpx;
}

.text-area {
  display: flex;
  justify-content: center;
  margin-top: 20px;
}

.title {
  font-size: 36rpx;
  color: #8f8f94;
}
.red {
  color: red;
}
.green {
  color: green;
}
</style>
