---
created: 2026-11-14T15:50
updated: 2026-12-08T21:45
---
bash docker_build_run.sh \                                                                                                       --build-target L2 \                                                                                                                                                                  
    --build-network blue \                                                                                                                                                                   --L1-image swr.cn-east-4.myhuaweicloud.com/omni/base-arm-openeuler-py311-a3:cann9.2.1-torch_npu2.12.0.post3-20261208171901 \                                                         
    --L2-image swr.cn-east-4.myhuaweicloud.com/omni-ci/omniinfer-a3-arm:v1.8.1.B012-202612081916-vllm \                                                                                  
    --branch v1.8.1.B012 \                                                                                                                                                               
    --framework-type vllm \                                                                                                                                                                  --npu-platform 910C \                                                                                                                                                                
    --arch aarch64 \                                                                                                                                                                     
    --install-modules "omni-models,omni-proxy,omni-cache,Pangu-FusionComm" \                                                                                                             
    --vllm-version "v0.25.1" \                                                                                                                                                           
    --skip-pull true \                                                                                                                                                                   
    --proxy "" \                                                                                                                                                                         
    --custom-ops "" \                                                                                                                                                                    
    --start-server false 