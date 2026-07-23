<template>
  <div class="relative w-screen h-screen bg-dark-primary overflow-y-hidden">
    <div class="w-full h-14 flex items-center justify-between bg-[#0F0F0F] px-4">
      <div class="flex items-end gap-2">
        <button class="relative w-11! h-8! mb-0.5">
          <IconLogo class="size-full! text-blue-800" />
        </button>
        <div>
          <h2 class="text-white text-base leading-tight">AEC LIMITED</h2>
          <p class="text-[11px] text-gray-500 font-light leading-tight">Internaltional company</p>
        </div>
      </div>

      <div class="relative drop-shadow-2xl ml-48!">
        <IconSearch class="size-4! text-white absolute top-1/2 left-3 -translate-y-1/2" filled />
        <input
          class="bg-black w-96 h-9 rounded-md outline-0 border border-white/15 ring-0 pl-9 pr-2.5 text-gray-200 text-sm font-light placeholder:text-[13px] placeholder:text-gray-600"
          placeholder="Search keyword ..." />
        <p
          class="absolute top-1/2 -translate-y-1/2 right-1.5 text-[11px] text-gray-200 px-2 rounded-sm py-1 bg-white/10">
          CTR + K</p>
      </div>

      <div class="flex items-center gap-3.5">
        <div class="flex items-center border-r border-r-gray-600 pr-3.5">
          <NuxtLink href="#" class="text-xs text-gray-300 font-semibold">
            Doc API
          </NuxtLink>
        </div>
        <div class="flex items-center gap-2.5 border-r border-r-gray-600 pr-3.5">
          <div class="size-2.5 rounded-full bg-green-600" />
          <span class="text-xs text-gray-300">Active</span>
        </div>
        <IconBell class="size-5! text-gray-200" filled />
        <IconMoon class="size-5! text-gray-200" filled />
        <button
          class="group/logout hover:border-blue-800 cursor-pointer px-2.5 pt-2 pb-2 rounded-md leading-tight border border-white/15 flex items-center gap-1.5">
          <span class="text-xs text-gray-100 group-hover/logout:text-gray-400">LYHEANG.DEV</span>
          <IconLogout class="size-4! text-blue-700 group-hover/logout:text-blue-600 duration-200" filled />
        </button>
      </div>
    </div>

    <div class="relative flex h-full w-full items-start">
      <div
        class="relative flex flex-col h-[calc(100%-56px)] w-62 max-w-62 shrink-0 border-r border-r-dark-primary-800 px-1 pt-2">
        <div class="flex flex-col grow px-5 overflow-y-auto">
          <div class="pb-4 border-b border-b-white/8">
            <span
              class="text-gray-600 text-xs px-2 py-1.5 rounded-sm bg-linear-to-r from-white/2 via-white/10 to-white/2">
              Overview</span>
            <div class="flex flex-col gap-2.5 mt-4">
              <div class="w-full flex items-center gap-2.5">
                <IconDashboard class="size-4! text-gray-500" filled />
                <span class="text-gray-100 text-[13px] hover:scale-110 duration-200 cursor-pointer">Dashboard</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px] hover:scale-110 duration-200 cursor-pointer">Configuration</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px] hover:scale-110 duration-200 cursor-pointer">Servers
                  Digonostic</span>
              </div>
            </div>
          </div>

          <div class="pb-4 pt-2 border-b border-b-white/8">
            <span
              class="text-gray-600 text-xs px-2 py-1.5 rounded-sm bg-linear-to-r from-white/2 via-white/10 to-white/2">
              Employee Module</span>
            <div class="flex flex-col gap-2.5 mt-4">
              <div class="w-full flex items-center gap-2.5">
                <IconDashboard class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage Employee</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage Contract</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage Resignation</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage Organization</span>
              </div>
            </div>
          </div>

          <div class="pb-4 pt-2 border-b border-b-white/8">
            <span
              class="text-gray-600 text-xs px-2 py-1.5 rounded-sm bg-linear-to-r from-white/2 via-white/10 to-white/2">
              Attendance Module</span>
            <div class="flex flex-col gap-2.5 mt-4">
              <div class="w-full flex items-center gap-2.5">
                <IconDashboard class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Import Attendance</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Synchronize Attendance</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Synitize Attendance</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Generate Detail Report</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Generate Summary Report</span>
              </div>
            </div>
          </div>
          <div class="pb-4 pt-2 border-b border-b-white/8">
            <span
              class="text-gray-600 text-xs px-2 py-1.5 rounded-sm bg-linear-to-r from-white/2 via-white/10 to-white/2">
              Leave Module</span>
            <div class="flex flex-col gap-2.5 mt-4">
              <div class="w-full flex items-center gap-2.5">
                <IconDashboard class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage Leave</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage Leave Type</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage Leave Balance</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">View Leave Stastistic</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Generate Detail Report</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Generate Summary Report</span>
              </div>
            </div>
          </div>

          <div class="pb-4 pt-2 border-b border-b-white/8">
            <span
              class="text-gray-600 text-xs px-2 py-1.5 rounded-sm bg-linear-to-r from-white/2 via-white/10 to-white/2">
              Payroll Module</span>
            <div class="flex flex-col gap-2.5 mt-4">
              <div class="w-full flex items-center gap-2.5">
                <IconDashboard class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Generate Payroll</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Generate Detail Report</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Generate Summary Report</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">View Payroll Stastistic</span>
              </div>
            </div>
          </div>

          <div class="pb-4 pt-2 border-b border-b-white/8">
            <span
              class="text-gray-600 text-xs px-2 py-1.5 rounded-sm bg-linear-to-r from-white/2 via-white/10 to-white/2">Warning
              Module</span>
            <div class="flex flex-col gap-2.5 mt-4">
              <div class="w-full flex items-center gap-2.5">
                <IconDashboard class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Issue Employee Penalty</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Issue Employee Warning</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Issue Attendance Warning</span>
              </div>
            </div>
          </div>

          <div class="pb-4 pt-2 border-b border-b-white/8">
            <span
              class="text-gray-600 text-xs px-2 py-1.5 rounded-sm bg-linear-to-r from-white/2 via-white/10 to-white/2">Approval
              Module</span>
            <div class="flex flex-col gap-2.5 mt-4">
              <div class="w-full flex items-center gap-2.5">
                <IconDashboard class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage Approval</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">View Statistic</span>
              </div>
            </div>
          </div>

          <div class="pb-4 pt-2 border-b border-b-white/8">
            <span
              class="text-gray-600 text-xs px-2 py-1.5 rounded-sm bg-linear-to-r from-white/2 via-white/10 to-white/2">Document
              Module</span>
            <div class="flex flex-col gap-2.5 mt-4">
              <div class="w-full flex items-center gap-2.5">
                <IconDashboard class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage Approval</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">View Statistic</span>
              </div>
            </div>
          </div>

          <div class="pb-4 pt-2 border-b border-b-white/8">
            <span
              class="text-gray-600 text-xs px-2 py-1.5 rounded-sm bg-linear-to-r from-white/2 via-white/10 to-white/2">Asset
              Module</span>
            <div class="flex flex-col gap-2.5 mt-4">
              <div class="w-full flex items-center gap-2.5">
                <IconDashboard class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage Assets</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage Assets Type</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">View Statistic</span>
              </div>
            </div>
          </div>

          <div class="pb-4 pt-2 border-b border-b-white/8">
            <span
              class="text-gray-600 text-xs px-2 py-1.5 rounded-sm bg-linear-to-r from-white/2 via-white/10 to-white/2">Audit
              & Log Module</span>
            <div class="flex flex-col gap-2.5 mt-4">
              <div class="w-full flex items-center gap-2.5">
                <IconDashboard class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Audit Employee Entity</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Audit Attendance Entity</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Audit Leave Entity</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Audit Approval Entity</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Audit Leave Entity</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Audit Payroll Entity</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Check Log Activity</span>
              </div>
            </div>
          </div>

          <div class="pb-4 pt-2 border-b border-b-white/8">
            <span
              class="text-gray-600 text-xs px-2 py-1.5 rounded-sm bg-linear-to-r from-white/2 via-white/10 to-white/2">System
              Module</span>
            <div class="flex flex-col gap-2.5 mt-4">
              <div class="w-full flex items-center gap-2.5">
                <IconDashboard class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage User</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Manage Permision</span>
              </div>
              <div class="w-full flex items-center gap-2.5">
                <IconServer class="size-4! text-gray-500" filled />
                <span class="text-gray-500 text-[13px]">Global Setting</span>
              </div>
            </div>
          </div>
        </div>

        <div class="bg-white/10 p-1 rounded-t-lg rounded-b-xs">
          <div class="border border-white/5 py-2.5 px-2.5 bg-black/20 rounded-lg flex items-center gap-2.5">
            <div class="relative size-10 p-1 bg-blue-600/10 rounded-full outline outline-gray-600">
              <NuxtImg src="/images/avatar.png" class="size-full object-cover rounded-full" />
            </div>
            <div class="flex items-center justify-between flex-1">
              <div>
                <h5 class="text-sm leading-snug text-bg-secondary dark:text-gray-50 font-medium">
                  Felix
                </h5>
                <p class="text-xs leading-snug text-gray-400">felix@gamil.com</p>
              </div>
              <IconLogout class="size-5! text-white" filled />
            </div>
          </div>

          <div class="flex items-center justify-between px-2 pt-2">
            <p class="text-gray-400 text-xs">Junly 23, 2026</p>
            <p class="text-white space-x-1">
              <span class="font-extralight">10:30:54</span>
              <span class="text-xs text-gray-400">AM</span>
            </p>
          </div>
        </div>
      </div>
      <div class="relative grow mx-5 py-2">
        <div class="grid grid-cols-5 gap-4">
          <div class="bg-white/5 border border-white/3 px-4 py-3 rounded-lg">
            <p
              class="text-gray-500 text-sm font-light px-1.5 bg-linear-to-r from-transparent via-blue-600/15 to-transparent w-fit py-1">
              Total Employee</p>
            <h2 class="text-gray-200 font-bold text-3xl pl-2 mt-1">1,000</h2>
          </div>

          <div class="bg-white/5 border border-white/3 px-4 py-3 rounded-lg">
            <p
              class="text-gray-500 text-sm font-light px-1.5 bg-linear-to-r from-transparent via-blue-600/15 to-transparent w-fit py-1">
              Total Leave</p>
            <h2 class="text-gray-200 font-bold text-3xl pl-2 mt-1">48</h2>
          </div>

          <div class="bg-white/5 border border-white/3 px-4 py-3 rounded-lg">
            <p
              class="text-gray-500 text-sm font-light px-1.5 bg-linear-to-r from-transparent via-blue-600/15 to-transparent w-fit py-1">
              Monthly Payroll Balance</p>
            <h2 class="text-gray-200 font-bold text-3xl pl-2 mt-1">$12,590</h2>
          </div>

          <div class="bg-white/5 border border-white/3 px-4 py-3 rounded-lg">
            <p
              class="text-gray-500 text-sm font-light px-1.5 bg-linear-to-r from-transparent via-blue-600/15 to-transparent w-fit py-1">
              Total Warning</p>
            <h2 class="text-gray-200 font-bold text-3xl pl-2 mt-1">290</h2>
          </div>

          <div class="bg-white/5 border border-white/3 px-4 py-3 rounded-lg">
            <p
              class="text-gray-500 text-sm font-light px-1.5 bg-linear-to-r from-transparent via-blue-600/15 to-transparent w-fit py-1">
              Total Assets</p>
            <h2 class="text-gray-200 font-bold text-3xl pl-2 mt-1">1400</h2>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import IconSearch from '~/assets/svg/search.svg'
import IconBell from '~/assets/svg/bell.svg'
import IconMoon from '~/assets/svg/moon.svg'
import IconLogo from '~/assets/svg/logo.svg'
import IconLogout from '~/assets/svg/logout.svg'
import IconDashboard from '~/assets/svg/dashboard.svg'
import IconServer from '~/assets/svg/server.svg'
</script>
