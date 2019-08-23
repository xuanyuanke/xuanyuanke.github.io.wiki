<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <style>
        html,body,#container{
            width: 100%;
            height: 100%;
        }
    </style>
    <script src="echarts.js"></script>
    <script src="https://echarts.baidu.com/resource/echarts-gl-latest/dist/echarts-gl.min.js"></script>
    <script src="shandong.js"></script>
</head>
<body>
<div id="container"></div>

</body>
<script>
    var myChart = echarts.init(document.getElementById('container'));
    var geoCoordMap = {
        '济南市':[117.121225,36.66466],
        '菏泽市':[115.480656,35.23375],
        '济宁市':[116.59,35.38],
        '德州市':[116.39,37.45],
        '聊城市':[115.97,36.45],
        '泰安市':[117.13,36.18],
        '临沂市':[118.35,35.05],
        '淄博市':[118.05,36.78],
        '枣庄市':[117.57,34.86],
        '滨州市':[118.03,37.36],
        '潍坊市':[119.1,36.62],
        '东营市':[118.49,37.46],
        '青岛市':[120.3,36.62],
        '烟台市':[120.9,37.32],
        '威海市':[122.1,37.2],
        '日照市':[119.1,35.62],
        '济宁市':[116.7,35.42],
        '莱芜市':[117.70,36.28],
    }
    var data = [
        {name: '济南市', value: 390},
        {name: '菏泽市', value: 158},
        {name: '德州市', value: 252},
        {name: '聊城市', value: 99},
        {name: '泰安市', value: 189},
        {name: '临沂市', value: 52},
        {name: '淄博市', value: 158},
        {name: '枣庄市', value: 152},
        {name: '滨州市', value: 189},
        {name: '潍坊市', value: 160},
        {name: '东营市', value: 80},
        {name: '青岛市', value: 180},
        {name: '烟台市', value: 190},
        {name: '威海市', value: 290},
        {name: '日照市', value: 190},
        {name: '济宁市', value: 190},
        {name: '莱芜市', value: 290},
    ];

    var convertData = function(data) {
        var res = [];
        for (var i = 0; i < data.length; i++) {
            var geoCoord = geoCoordMap[data[i].name];
            if (geoCoord) {
                res.push({
                    name: data[i].name,
                    value: geoCoord.concat(data[i].value)
                });
            }
        }
        return res;
    };

    option = {
        backgroundColor: '#00bcd4',
        title: {
            text: '',
            x: 'left',
            top: "10",
            textStyle: {
                color: '#000',
                fontSize: 14
            }
        },
        tooltip: {
            show: true,
            // formatter:(params)=>{
            //   let data = "测试1:"+params.name + "<br/>"+"值:"+ params.value[2]+"<br/>"+"地理坐标:[" + params.value[0]+","+params.value[1] +"]";
            //   return data;
            // },
        },
        visualMap: [{
            show: false,
            type: 'continuous',
            seriesIndex: 0,
            text: ['山东3D图'],
            calculable: true,
            max: 600,
            inRange: {
                color: ['#87aa66', '#eba438', '#d94d4c']
            }
        }],
        geo: {
                    show: true,
                    map: '山东',
                    roam: false,
                    zoom: 1,
                    center: [108.5, 30],  //中心点
                    label: {
                        emphasis: {
                            show: false
                        }
                    },
                    itemStyle: {
                        normal: {
                            borderColor: 'rgba(147, 235, 248, 1)',
                            borderWidth: 1,
                            
                            // shadowColor: 'rgba(128, 217, 248, 1)',
                            // shadowColor: 'rgba(255, 255, 255, 1)',
                            // shadowOffsetX: -2,
                            // shadowOffsetY: 2,
                            // shadowBlur: 10
                        },
                        emphasis: {
                            areaColor: '#389BB7',
                            borderWidth: 0
                        },
                        areaColor: {
                                color: {
                                    type: 'radial',
                                    x: 0.5,
                                    y: 0.5,
                                    r: 0.5,
                                    colorStops: [{
                                        offset: 0, color: 'red' // 0% 处的颜色
                                    }, {
                                        offset: 1, color: 'blue' // 100% 处的颜色
                                    }],
                                    global: false // 缺省为 false
                                }
                            },
                    }
                },
        geo3D: {
            map: '山东',
            zoom: 1,
            
            label: {
                show: true,
                textStyle: {
                    color: "#fff", // 地图初始化区域字体颜色
                    fontSize: 12, // 字体大小
                    opacity: 1, // 字体透明度
                    backgroundColor: "#020933" // 字体背景色
                }
            },
            itemStyle: {
                areaColor: 'rgb(62,215,213)', // 是否平铺, 可以是 'repeat-x', 'repeat-y', 'no-repeat'},
                opacity: 0.1,
                borderWidth: 0.8,
                borderColor: 'rgb(62,215,213)'
            },
            emphasis: {
                label: {
                show: true,
                textStyle: {
                    color: '#fff',
                    fontSize: 16,
                    backgroundColor: 'rgba(0,23,11,0)'
                }
            }
            },
            light: { //光照阴影
            main: {
                color: '#fff', //光照颜色
                intensity: 1.2, //光照强度
                //shadowQuality: 'high', //阴影亮度
                shadow: false, //是否显示阴影
                alpha: 55,
                beta: 10
            },
            ambient: {
                intensity: 0.3
            }
        },
            viewControl: {
                autoRotate: false,
                minBeta: -300,
                maxBeta: 360,
                alpha: 180 // 让canvas在x轴有一定的倾斜角度
            }
        },
        series: [{
            name: 'bar3D',
            type: "bar3D",
            coordinateSystem: 'geo3D',
            barSize: 1, //柱子粗细
            shading: 'lambert',
            opacity: 1,
            bevelSize: 0.3,
            label: {
                show: false,
                formatter: '{b}'
            },
            data: convertData(data),
            zlevel: 1
        }
        // ,
    //     {type: 'map',
    //     map: '山东',
    //     tooltip: {
    //         show: false
    //     },
    //     label: {
    //         emphasis: {
    //             show: false
    //         }
    //     },
    //     top: '10%',
    //     roam: false,
    //     itemStyle: {
    //         normal: {
    //             borderColor: 'rgba(147, 235, 248, 0.6)',
    //             borderWidth: 0.8,
    //             //areaColor: 'rgba(147, 235, 248, 0)',
    //             areaColor: {
    //                 type: 'linear-gradient',
    //                 x: 0,
    //                 y: 30,
    //                 x2: 7,
    //                 y2: 0,
    //                 colorStops: [{
    //                     offset: 0,
    //                     color: '#009DA1' // 0% 处的颜色
    //                 }, {
    //                     offset: 1,
    //                     color: '#005B9E' // 50% 处的颜色
    //                 }],
    //                 global: true // 缺省为 false
    //             },
    //         },
    //         emphasis: {
    //             areaColor: 'rgba(147, 235, 248, 0)'
    //         }
    //     }
        
    // }
]
    }
    myChart.setOption(option)
</script>
</html>

