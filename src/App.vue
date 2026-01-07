<script setup>
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from '@/components/ui/card'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { Dialog, DialogContent, DialogDescription, DialogFooter, DialogHeader, DialogTitle, DialogTrigger } from '@/components/ui/dialog'
import { Badge } from '@/components/ui/badge'
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar'
import { Separator } from '@/components/ui/separator'
import { ref } from 'vue'

const showDialog = ref(false)

// Sample data for the dashboard
const stats = [
  { name: 'Total Revenue', value: '$45,231.89', change: '+20.1% from last month' },
  { name: 'Subscriptions', value: '+2350', change: '+180.1% from last month' },
  { name: 'Sales', value: '+12,234', change: '+19% from last month' },
  { name: 'Active Now', value: '+573', change: '+201 since last hour' },
]

const recentSales = [
  { id: 1, name: 'Olivia Martin', email: 'olivia.martin@email.com', amount: '$1,999.00' },
  { id: 2, name: 'Jackson Lee', email: 'jackson.lee@email.com', amount: '$39.00' },
  { id: 3, name: 'Isabella Nguyen', email: 'isabella.nguyen@email.com', amount: '$299.00' },
  { id: 4, name: 'William Kim', email: 'will@email.com', amount: '$99.00' },
  { id: 5, name: 'Sofia Davis', email: 'sofia.davis@email.com', amount: '$39.00' },
]
</script>

<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Header -->
    <header class="bg-white border-b border-gray-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-16 items-center">
          <div class="flex items-center">
            <h1 class="text-xl font-bold text-gray-900">Dashboard</h1>
          </div>
          <div class="flex items-center space-x-4">
            <Button variant="outline" size="sm">Settings</Button>
            <div class="flex items-center space-x-2">
              <Avatar>
                <AvatarImage src="https://github.com/shadcn.png" alt="@shadcn" />
                <AvatarFallback>CN</AvatarFallback>
              </Avatar>
              <span class="text-sm font-medium text-gray-700">Admin</span>
            </div>
          </div>
        </div>
      </div>
    </header>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      <!-- Stats Cards -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
        <Card v-for="stat in stats" :key="stat.name" class="shadow-sm">
          <CardHeader class="pb-3">
            <CardDescription>{{ stat.name }}</CardDescription>
            <CardTitle class="text-2xl">{{ stat.value }}</CardTitle>
          </CardHeader>
          <CardContent>
            <div class="text-xs text-muted-foreground">
              {{ stat.change }}
            </div>
          </CardContent>
        </Card>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Recent Sales Card -->
        <Card class="lg:col-span-2 shadow-sm">
          <CardHeader>
            <CardTitle>Recent Sales</CardTitle>
            <CardDescription>
              You made 265 sales this month.
            </CardDescription>
          </CardHeader>
          <CardContent>
            <div class="space-y-8">
              <div v-for="sale in recentSales" :key="sale.id" class="flex items-center">
                <Avatar class="h-9 w-9">
                  <AvatarImage src="https://github.com/shadcn.png" alt="Avatar" />
                  <AvatarFallback>{{ sale.name.split(' ').map(n => n[0]).join('') }}</AvatarFallback>
                </Avatar>
                <div class="ml-4 space-y-1">
                  <p class="text-sm font-medium leading-none">{{ sale.name }}</p>
                  <p class="text-sm text-muted-foreground">{{ sale.email }}</p>
                </div>
                <div class="ml-auto font-medium">{{ sale.amount }}</div>
              </div>
            </div>
          </CardContent>
        </Card>

        <!-- Activity Card -->
        <Card class="shadow-sm">
          <CardHeader>
            <CardTitle>Activity</CardTitle>
            <CardDescription>
              Recent activity from your team.
            </CardDescription>
          </CardHeader>
          <CardContent>
            <div class="space-y-4">
              <div class="flex items-start">
                <div class="ml-4 space-y-1">
                  <p class="text-sm font-medium leading-none">You completed sale</p>
                  <p class="text-sm text-muted-foreground">January 1, 2024</p>
                </div>
              </div>
              <Separator />
              <div class="flex items-start">
                <div class="ml-4 space-y-1">
                  <p class="text-sm font-medium leading-none">You added a new team member</p>
                  <p class="text-sm text-muted-foreground">January 1, 2024</p>
                </div>
              </div>
              <Separator />
              <div class="flex items-start">
                <div class="ml-4 space-y-1">
                  <p class="text-sm font-medium leading-none">You purchased a premium plan</p>
                  <p class="text-sm text-muted-foreground">January 1, 2024</p>
                </div>
              </div>
              <Separator />
              <div class="flex items-start">
                <div class="ml-4 space-y-1">
                  <p class="text-sm font-medium leading-none">You created a new project</p>
                  <p class="text-sm text-muted-foreground">January 1, 2024</p>
                </div>
              </div>
            </div>
          </CardContent>
        </Card>
      </div>

      <!-- Additional Content -->
      <div class="mt-8 grid grid-cols-1 md:grid-cols-2 gap-6">
        <Card class="shadow-sm">
          <CardHeader>
            <CardTitle>Team Members</CardTitle>
            <CardDescription>
              Manage your team members and their permissions.
            </CardDescription>
          </CardHeader>
          <CardContent>
            <div class="flex space-x-4 mb-4">
              <Avatar>
                <AvatarImage src="https://github.com/shadcn.png" alt="@shadcn" />
                <AvatarFallback>CN</AvatarFallback>
              </Avatar>
              <Avatar>
                <AvatarImage src="https://github.com/shadcn.png" alt="@shadcn" />
                <AvatarFallback>JL</AvatarFallback>
              </Avatar>
              <Avatar>
                <AvatarImage src="https://github.com/shadcn.png" alt="@shadcn" />
                <AvatarFallback>IN</AvatarFallback>
              </Avatar>
              <Button variant="outline" size="icon" class="rounded-full">
                <span class="text-lg">+</span>
              </Button>
            </div>
            <Button class="w-full">Manage Team</Button>
          </CardContent>
        </Card>

        <Card class="shadow-sm">
          <CardHeader>
            <CardTitle>Notifications</CardTitle>
            <CardDescription>
              Configure your notification settings.
            </CardDescription>
          </CardHeader>
          <CardContent>
            <div class="space-y-4">
              <div class="flex items-center justify-between">
                <span>Push Notifications</span>
                <Button variant="outline" size="sm">Enable</Button>
              </div>
              <div class="flex items-center justify-between">
                <span>Email Alerts</span>
                <Button variant="outline" size="sm">Enable</Button>
              </div>
              <div class="flex items-center justify-between">
                <span>Newsletter</span>
                <Button variant="outline" size="sm">Enable</Button>
              </div>
            </div>
          </CardContent>
        </Card>
      </div>
    </div>

    <!-- Dialog Component -->
    <Dialog v-model:open="showDialog">
      <DialogContent class="sm:max-w-[425px]">
        <DialogHeader>
          <DialogTitle>Sign In Successful</DialogTitle>
          <DialogDescription>
            Your sign in request has been processed successfully.
          </DialogDescription>
        </DialogHeader>
        <div class="py-4">
          <p>Welcome to our application! Your session has been established.</p>
        </div>
        <DialogFooter>
          <Button @click="showDialog = false">Continue</Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  </div>
</template>

<style scoped>
/* Scoped styles can go here if needed */
</style>
