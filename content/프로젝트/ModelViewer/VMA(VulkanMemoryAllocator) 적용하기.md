---
title: VMA(VulkanMemoryAllocator) 적용하기
description: ""
date: 2026-11-25T00:01:18+09:00
updated: 2026-11-25T22:30:50+09:00
draft: true
tags: []
---
  
  

## VMA

### 환경 설정

// 나도 할 거 없음.

Vulkan 정적 라이브러리(예: Windows의 "vulkan-1.lib")와 링크를 걸 경우:

아무것도 할 필요 없어.

VMA는 매크로 VMA_STATIC_VULKAN_FUNCTIONS가 기본적으로 1로 정의되어 있기 때문에 이들을 사용합니다.

  
  

### 기본 개념 -  안내 사항

// 1. Create하면, VmaAllocation과 vk buffer/image 같은 객체를 얻는데, VmaAllocation의 접근은 외부 동기화 되어야 한다.(스레드세이프X)

// VmaVirtualBlock도 마찬가지이다.

  

// 2. 사용하다보면 검증 레이어 경고가 뜰 수도 있다고 한다. - 근데 웃긴건 버그일 수도 아닐 수도 있다는 점.

이 라이브러리를 사용할 때 Vulkan 검증 계층에서 발송되는 다음과 같은 유형의 경고를 만날 수 있습니다. 이것들이 반드시 버그를 의미하는 건 아니니, 그냥 무시해야 할 수도 있습니다.

  

이미지를 레이아웃 VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL으로 매핑하면 이 메모리가 기기에서 사용될 경우 정의되지 않은 동작이 발생할 수 있습니다. GENERAL 또는 PREINITIALIZED만 사용해야 합니다.

버퍼나 이미지를 매핑할 때 발생하는데, 라이브러리가 전체 VkDeviceMemory 블록을 매핑하기 때문인데, 특히 인텔처럼 통합 메모리를 가진 GPU에서는 서로 다른 유형의 이미지와 버퍼가 함께 모일 수 있습니다.

비선형 이미지 0xebc91은 리니어 버퍼 0xeb8e4으로 앨리어싱되어 버그를 시사할 수 있습니다.

조각 모음을 사용할 때 발생할 수 있습니다.

  

// 3. VMAA 플래그에 대한 내용은 아래 링크에서 설명을 확인하자.

https://gpuopen-librariesandsdks.github.io/VulkanMemoryAllocator/html/group__group__alloc.html#ggad9889c10c798b040d59c92f257cae597a3fc311d855c2ff53f1090ef5c722b38f

  

### VMA Allocator 만들기

예제

// 이 두 매크로는 필요없음. static lib 링크라서 VMA_STATIC_VULKAN_FUNCTIONS 1인 상태이므로. 진짜 아무것도할 필요 없음.

// 애초에 코드 예시는 동적으로 함수 가져오는 예시코드임.

#define VMA_STATIC_VULKAN_FUNCTIONS 0

#define VMA_DYNAMIC_VULKAN_FUNCTIONS 1

// 이건 필요한건가?

#define VMA_IMPLEMENTATION

// 이 안에 vulkan.h를 인클루드하고 있어서 Gfx.h에 이걸로 교차하면 될 것으로 보임.(이거 하나만 인클루드하면 됨)

// 따라서 아래 Include 전에 windows.h의 NO_MINMAX 매크로, VK_USE_PLATFORM_WIN32_KHR 매그로와 VMA_IMPLEMENTATION만 추가로 배치하면 필요한 의존성까지 다 처리될 듯.

#include "vk_mem_alloc.h"

...

VmaVulkanFunctions vulkanFunctions = {};

vulkanFunctions.vkGetInstanceProcAddr = &vkGetInstanceProcAddr;

vulkanFunctions.vkGetDeviceProcAddr = &vkGetDeviceProcAddr;

 // VMA Allcator 개채 만들기 위한 처리.

VmaAllocatorCreateInfo allocatorCreateInfo = {};

// 확장 킨게 있으면 VMA flag 대비 표 보고 VMA에도 대응해주기

// 대응 표 - https://gpuopen-librariesandsdks.github.io/VulkanMemoryAllocator/html/group__group__init.html#ga4f87c9100d154a65a4ad495f7763cf7c

allocatorCreateInfo.flags = VMA_ALLOCATOR_CREATE_EXT_MEMORY_BUDGET_BIT;

// 버전은 기본 값 1.0이므로 직접 원하는 버전을 설정해 줘야 해당 버전 기능을 사용한다.(VkHelper로 담아뒀었음)

allocatorCreateInfo.vulkanApiVersion = VK_API_VERSION_1_2;

allocatorCreateInfo.physicalDevice = physicalDevice;

// 전역 상태가 없어서 멀티스레드에서 크게 걸릴점은 없다고 한다. Device당 allocator 하나 정도면 충분하다고 한다.

allocatorCreateInfo.device = device;

// 기본 블록 사이즈는 256mb인데 이정도면 충분하다고 함. 어짜피 큰 사이즈는 아래 dedicated 플래그 줘서 사용하는 걸로. 바이트 단위

allocatorCreateInfo.referredLargeHeapBlockSize = 256;

allocatorCreateInfo.instance = instance;

allocatorCreateInfo.pVulkanFunctions = &vulkanFunctions;

// VkHelper에 넣어두면 되지 않을까? 혹은...ResourceManager가 들고 있다던지? -범위를 좀게 잡을 수 있으면 잡고, 안되면 Helper로.

VmaAllocator allocator;

vmaCreateAllocator(&allocatorCreateInfo, &allocator);

 // VMA 사용 예시

 VkBufferCreateInfo bufferInfo = { VK_STRUCTURE_TYPE_BUFFER_CREATE_INFO };

bufferInfo.size = 65536;

bufferInfo.usage = VK_BUFFER_USAGE_VERTEX_BUFFER_BIT | VK_BUFFER_USAGE_TRANSFER_DST_BIT;

 // POOL 이니 뭐니 그런건 필요 없는건지 싶음. -> Pool은 사용자 정의 할당자를 만들 때 사용한다. 굳이 필요 없음.

 // Pool 쓰면 나머지 필드들은 무시되므로 Pool은 비워둔다.

VmaAllocationCreateInfo allocInfo = {};

// VMA 버전 3 이상부터는  VMA_MEMORY_USAGE_AUTO로 두는 것이 권장이라고 한다. 다른 값들도 있긴한데 하위호환성이고 안쓰는듯

// DYnamic데이터처럼 CPU단에 두고 싶으면,  VMA_MEMORY_USAGE_AUTO_PREFER_HOST 로 지정해둬도 된다.(VMA_MEMORY_USAGE_AUTO_PREFER_DEVICE)

// 물론 이건 vmaCreate~~류의 함수를 쓸 때 기준이다.(VkCreateInfo 전달받는 함수)

allocInfo.usage = VMA_MEMORY_USAGE_AUTO;

VkBuffer buffer;

VmaAllocation allocation;

// Allcator가 아닌 Allocation 정보로 보이는객체를 반환함

vmaCreateBuffer(allocator, &bufferInfo, &allocInfo, &buffer, &allocation, nullptr);

  

### 적절한 MemoryTypeIndex 찾기

// VMA가 Vk를 래핑해준 것 같다. 아래 함수들을 사용하면 된다.

// CreateInfo들을 채운뒤 전달하면 MemoryTypeIndex를 반환해주는 듯. (실패하면 VK_ERROR_FEATURE_NOT_PRESENT 반환)

 vmaFindMemoryTypeIndexForBufferInfo(), vmaFindMemoryTypeIndexForImageInfo(), vmaFindMemoryTypeIndex().

  
  

### 리소스 생성하기

// 아래 두 함수를 사용해야 create+DeviceMemory bind를 자동으로 해준다. 좀 더 편하니 안쓸 이유가 없다.

함수 vmaCreateBuffer()와 vmaCreateImage()를 사용할 수 있습니다.

  

//제거는 vmaDestroy~~ 쓰면 된다.

  
  

### Host_VISIBLE 관련

// CPU -> HostMEM (Memcpy)

// staging 하고 싶으면, allocCreateInfo. 깃발 = VMA_ALLOCATION_CREATE_HOST_ACCESS_SEQUENTIAL_WRITE_BIT; 를 사용한다.

// 단, 아래 api를 사용하려면 VMA_ALLOCATION_CREATE_MAPPED_BIT; 플래그도 추가한다.

// 종합하면 위 두 플래그가 있어야 한다.(하나는 memcpy한다는 의미, 하나는 포인터 얻어올 수 있도록 하는 의미)

vmaCopyMemoryToAllocation()

  

// 실제 쓰기

이 객체들을 초기화하는 경우:

구조 ConstantBuffer

{

    ...

};

ConstantBuffer constantBufferData = ...

VmaAllocator 할당자 = ...

VkBuffer constantBuffer = ...

VmaAllocation constantBufferAllocation = ...

다음 코드를 사용하여 버퍼를 매핑하고 채울 수 있습니다:

  

#### staging 버퍼에 CPU 쓰기 - 1

// VMA_ALLOCATION_CREATE_MAPPED_BIT 플래그가 있어야 함을 잊지 말자.

void* mappedData;

vmaMapMemory(allocator, constantBufferAllocation, &mappedData);

memcpy(mappedData, &constantBufferData, sizeof(constantBufferData));

vmaUnmapMemory(allocator, constantBufferAllocation);

// 이 경우, Host_Coherent 아니면 직접 flush 해야할 것이다.

  

#### staging 버퍼에 CPU 쓰기 - 2

// 이걸 쓰면 내부적으로 map -copy - unmap -flush 다 해준다

// VMA_ALLOCATION_CREATE_MAPPED_BIT 플래그가 있어야 함을 잊지 말자.

vmaCopyMemoryToAllocation(allocator, myData, stagingAlloc, 0, myDataSize);

  
  

#### persistant 버퍼 만들기.

// 플래그는 아래와 같이 지정한다.

allocInfo. requiredFlags = VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT;

allocInfo. preferredFlags = VK_MEMORY_PROPERTY_HOST_COHERENT_BIT | VK_MEMORY_PROPERTY_HOST_CACHED_BIT;

// 지속 매핑이니까 어디든지 읽어도 되도록.

allocInfo. 깃발 = VMA_ALLOCATION_CREATE_HOST_ACCESS_RANDOM_BIT | VMA_ALLOCATION_CREATE_MAPPED_BIT;

  
  

### Device_Local 관련

VkImageCreateInfo imgCreateInfo = { VK_STRUCTURE_TYPE_IMAGE_CREATE_INFO };

imgCreateInfo.imageType = VK_IMAGE_TYPE_2D;

imgCreateInfo.extent.width = 3840;

imgCreateInfo.extent.height = 2160;

imgCreateInfo.extent.depth = 1;

imgCreateInfo.mipLevels = 1;

imgCreateInfo.arrayLayers = 1;

imgCreateInfo.format = VK_FORMAT_R8G8B8A8_UNORM;

imgCreateInfo.tiling = VK_IMAGE_TILING_OPTIMAL;

imgCreateInfo.initialLayout = VK_IMAGE_LAYOUT_UNDEFINED;

imgCreateInfo.usage = VK_IMAGE_USAGE_SAMPLED_BIT | VK_IMAGE_USAGE_COLOR_ATTACHMENT_BIT;

imgCreateInfo.samples = VK_SAMPLE_COUNT_1_BIT;

VmaAllocationCreateInfo allocCreateInfo = {};

allocCreateInfo. 사용 = VMA_MEMORY_USAGE_AUTO;

// 다시 만들거라던지, 렌더타겟처럼 크기가 크다면, 해당 플래그 고려. 다만, 정확히 어떤 동작을 하는지는 설명을 안해줬음.

allocCreateInfo. 깃발 = VMA_ALLOCATION_CREATE_DEDICATED_MEMORY_BIT;

allocCreateInfo. priority = 1.0f;

VkImage img;

VmaAllocation alloc;

vmaCreateImage(allocator, &imgCreateInfo, &allocCreateInfo, &img, &alloc, nullptr);

  
  

#### 스테이징 버퍼 GPU로 전송하기

// vkCopyBuffer 그런 api 이용하면 된다. 즉, 따로 바꿔줘야할 것은 없다. 이 부분은 VMA가 아니라 Vk 영역

  
  
  
  

### 제거

// Entire program...

 // 프로그램 끝날 때 제거 처리 - Device 제거 전에 호출해서 막판에 메모리 날리면 될 듯.

// At the end, don't forget to:

vmaDestroyAllocator(allocator);
