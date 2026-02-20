# 구독 관리자 앱 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** iOS/Android 구독 관리 앱 MVP를 Expo + Supabase + Clerk으로 구현하고 App Store / Play Store에 배포한다.

**Architecture:** Expo Router v3 파일 기반 라우팅으로 4탭 구조(홈/목록/통계/설정)를 구성하고, Clerk으로 인증(Google + Apple + 이메일)을 처리하며, Supabase PostgreSQL에 구독 데이터를 저장한다. Supabase Edge Functions가 매일 알림 스케줄링을 담당하고 Expo Push Notifications로 사용자에게 결제 예정 알림을 전송한다.

**Tech Stack:** Expo SDK 52, TypeScript, Expo Router v3, NativeWind, Clerk, Supabase, TanStack Query, Zustand, MMKV, FlashList, React Hook Form + Zod, Reanimated 3, Expo Push Notifications, ExchangeRate-API, Google AdMob, Formspree, Sentry, EAS Build

---

## Week 1: 기반 설정

---

### Task 1: Expo 프로젝트 생성

**Files:**
- Create: `package.json`, `app.json`, `tsconfig.json` (자동 생성)
- Modify: `app.json` (앱 이름, 번들 ID 설정)

**Step 1: Expo 프로젝트 생성**

```bash
npx create-expo-app@latest subscription-manager --template blank-typescript
cd subscription-manager
```

**Step 2: Expo Router 설치**

```bash
npx expo install expo-router expo-constants expo-linking expo-status-bar react-native-safe-area-context react-native-screens
```

**Step 3: app.json 설정**

```json
{
  "expo": {
    "name": "구독 관리자",
    "slug": "subscription-manager",
    "scheme": "subscription-manager",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "ios": {
      "supportsTablet": false,
      "bundleIdentifier": "com.yourname.subscriptionmanager"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      },
      "package": "com.yourname.subscriptionmanager"
    },
    "plugins": ["expo-router"]
  }
}
```

**Step 4: package.json main 필드 설정**

```json
{
  "main": "expo-router/entry"
}
```

**Step 5: 실행 확인**

```bash
npx expo start
```
Expected: Metro bundler 시작, QR 코드 출력

**Step 6: Commit**

```bash
git init
git add .
git commit -m "feat: initialize Expo project with Router v3"
```

---

### Task 2: NativeWind 설치 및 설정

**Files:**
- Create: `tailwind.config.js`, `babel.config.js`, `global.css`
- Modify: `app/_layout.tsx`

**Step 1: NativeWind 설치**

```bash
npx expo install nativewind tailwindcss react-native-reanimated react-native-safe-area-context
```

**Step 2: tailwind.config.js 생성**

```js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./app/**/*.{js,jsx,ts,tsx}", "./components/**/*.{js,jsx,ts,tsx}"],
  presets: [require("nativewind/preset")],
  theme: {
    extend: {
      colors: {
        primary: "#6366f1",
        secondary: "#f1f5f9",
      },
    },
  },
  plugins: [],
};
```

**Step 3: global.css 생성**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

**Step 4: babel.config.js 설정**

```js
module.exports = function (api) {
  api.cache(true);
  return {
    presets: [
      ["babel-preset-expo", { jsxImportSource: "nativewind" }],
      "nativewind/babel",
    ],
  };
};
```

**Step 5: metro.config.js 생성**

```js
const { getDefaultConfig } = require("expo/metro-config");
const { withNativeWind } = require("nativewind/metro");

const config = getDefaultConfig(__dirname);

module.exports = withNativeWind(config, { input: "./global.css" });
```

**Step 6: Commit**

```bash
git add .
git commit -m "feat: add NativeWind + Tailwind CSS setup"
```

---

### Task 3: Supabase 프로젝트 설정

**Files:**
- Create: `lib/supabase.ts`, `.env.local`
- Create: Supabase SQL (대시보드에서 실행)

**Step 1: Supabase 패키지 설치**

```bash
npx expo install @supabase/supabase-js @react-native-async-storage/async-storage
```

**Step 2: .env.local 생성**

```env
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=your-clerk-key
```

**Step 3: lib/supabase.ts 생성**

```typescript
import { createClient } from "@supabase/supabase-js";
import AsyncStorage from "@react-native-async-storage/async-storage";

const supabaseUrl = process.env.EXPO_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    storage: AsyncStorage,
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: false,
  },
});
```

**Step 4: Supabase 대시보드에서 SQL 실행**

```sql
-- preset_services 테이블
CREATE TABLE preset_services (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name          TEXT NOT NULL,
  logo_url      TEXT,
  category      TEXT NOT NULL,
  default_price NUMERIC(10,2),
  currency      TEXT DEFAULT 'KRW',
  billing_cycle TEXT DEFAULT 'monthly',
  cancel_url    TEXT,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- subscriptions 테이블
CREATE TABLE subscriptions (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id           TEXT NOT NULL,
  preset_id         UUID REFERENCES preset_services(id),
  name              TEXT NOT NULL,
  logo_url          TEXT,
  amount            NUMERIC(10,2) NOT NULL,
  currency          TEXT DEFAULT 'KRW',
  billing_cycle     TEXT DEFAULT 'monthly',
  next_billing_date DATE NOT NULL,
  category          TEXT,
  notify_d3         BOOLEAN DEFAULT TRUE,
  notify_d1         BOOLEAN DEFAULT TRUE,
  is_active         BOOLEAN DEFAULT TRUE,
  created_at        TIMESTAMPTZ DEFAULT NOW()
);

-- RLS 활성화
ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;
CREATE POLICY "users_own_subscriptions" ON subscriptions
  FOR ALL USING (user_id = (auth.jwt() ->> 'sub'));

-- notification_logs 테이블
CREATE TABLE notification_logs (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  subscription_id UUID REFERENCES subscriptions(id) ON DELETE CASCADE,
  sent_at         TIMESTAMPTZ DEFAULT NOW(),
  type            TEXT NOT NULL
);

-- 프리셋 데이터 삽입
INSERT INTO preset_services (name, category, default_price, currency, billing_cycle) VALUES
  ('넷플릭스', 'OTT', 17000, 'KRW', 'monthly'),
  ('유튜브 프리미엄', 'OTT', 14900, 'KRW', 'monthly'),
  ('티빙', 'OTT', 13900, 'KRW', 'monthly'),
  ('웨이브', 'OTT', 13900, 'KRW', 'monthly'),
  ('애플 TV+', 'OTT', 9900, 'KRW', 'monthly'),
  ('쿠팡 로켓와우', '생활', 7890, 'KRW', 'monthly'),
  ('네이버 플러스 멤버십', '생활', 6900, 'KRW', 'monthly'),
  ('멜론', '생활', 10900, 'KRW', 'monthly'),
  ('스포티파이', '생활', 10900, 'KRW', 'monthly'),
  ('카카오 이모티콘 플러스', '생활', 3900, 'KRW', 'monthly'),
  ('노션', '업무', 16000, 'KRW', 'monthly'),
  ('ChatGPT Plus', '업무', 27000, 'KRW', 'monthly'),
  ('Claude Pro', '업무', 27000, 'KRW', 'monthly'),
  ('GitHub', '업무', 13000, 'KRW', 'monthly'),
  ('어도비 CC', '업무', 35000, 'KRW', 'monthly');
```

**Step 5: Commit**

```bash
git add lib/supabase.ts .env.local
git commit -m "feat: add Supabase client and DB schema"
```

---

### Task 4: Clerk 인증 설정

**Files:**
- Create: `app/_layout.tsx`
- Modify: `app.json` (Clerk scheme 추가)

**Step 1: Clerk 패키지 설치**

```bash
npx expo install @clerk/clerk-expo expo-secure-store
```

**Step 2: app/_layout.tsx 생성**

```typescript
import { ClerkProvider, useAuth } from "@clerk/clerk-expo";
import { Slot, useRouter, useSegments } from "expo-router";
import * as SecureStore from "expo-secure-store";
import { useEffect } from "react";
import "../global.css";

const tokenCache = {
  async getToken(key: string) {
    return SecureStore.getItemAsync(key);
  },
  async saveToken(key: string, value: string) {
    return SecureStore.setItemAsync(key, value);
  },
};

function AuthGuard() {
  const { isSignedIn, isLoaded } = useAuth();
  const segments = useSegments();
  const router = useRouter();

  useEffect(() => {
    if (!isLoaded) return;
    const inAuthGroup = segments[0] === "(auth)";
    if (!isSignedIn && !inAuthGroup) {
      router.replace("/(auth)/sign-in");
    } else if (isSignedIn && inAuthGroup) {
      router.replace("/(tabs)");
    }
  }, [isSignedIn, isLoaded]);

  return <Slot />;
}

export default function RootLayout() {
  return (
    <ClerkProvider
      publishableKey={process.env.EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY!}
      tokenCache={tokenCache}
    >
      <AuthGuard />
    </ClerkProvider>
  );
}
```

**Step 3: 실행 확인**

```bash
npx expo start
```
Expected: 앱 실행 시 sign-in 화면으로 리다이렉트

**Step 4: Commit**

```bash
git add .
git commit -m "feat: add Clerk authentication with Google/Apple/Email"
```

---

### Task 5: 로그인 화면 구현

**Files:**
- Create: `app/(auth)/sign-in.tsx`
- Create: `app/(auth)/_layout.tsx`

**Step 1: auth 레이아웃 생성**

```typescript
// app/(auth)/_layout.tsx
import { Stack } from "expo-router";

export default function AuthLayout() {
  return <Stack screenOptions={{ headerShown: false }} />;
}
```

**Step 2: 로그인 화면 생성**

```typescript
// app/(auth)/sign-in.tsx
import { useOAuth, useSignIn } from "@clerk/clerk-expo";
import { useRouter } from "expo-router";
import { useState } from "react";
import { Text, TextInput, TouchableOpacity, View, Alert } from "react-native";
import * as WebBrowser from "expo-web-browser";

WebBrowser.maybeCompleteAuthSession();

export default function SignInScreen() {
  const { startOAuthFlow: startGoogleOAuth } = useOAuth({ strategy: "oauth_google" });
  const { startOAuthFlow: startAppleOAuth } = useOAuth({ strategy: "oauth_apple" });
  const { signIn, setActive, isLoaded } = useSignIn();
  const router = useRouter();
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const handleGoogleSignIn = async () => {
    try {
      const { createdSessionId, setActive: oauthSetActive } = await startGoogleOAuth();
      if (createdSessionId) {
        await oauthSetActive!({ session: createdSessionId });
        router.replace("/(tabs)");
      }
    } catch (err) {
      Alert.alert("오류", "Google 로그인에 실패했습니다.");
    }
  };

  const handleAppleSignIn = async () => {
    try {
      const { createdSessionId, setActive: oauthSetActive } = await startAppleOAuth();
      if (createdSessionId) {
        await oauthSetActive!({ session: createdSessionId });
        router.replace("/(tabs)");
      }
    } catch (err) {
      Alert.alert("오류", "Apple 로그인에 실패했습니다.");
    }
  };

  const handleEmailSignIn = async () => {
    if (!isLoaded) return;
    try {
      const result = await signIn.create({ identifier: email, password });
      await setActive({ session: result.createdSessionId });
      router.replace("/(tabs)");
    } catch (err) {
      Alert.alert("오류", "이메일 로그인에 실패했습니다.");
    }
  };

  return (
    <View className="flex-1 bg-white justify-center px-6">
      <Text className="text-3xl font-bold text-center mb-2">구독 관리자</Text>
      <Text className="text-gray-500 text-center mb-8">내 구독을 한 눈에 관리하세요</Text>

      <TouchableOpacity
        onPress={handleGoogleSignIn}
        className="bg-white border border-gray-300 rounded-xl py-4 mb-3 items-center"
      >
        <Text className="font-semibold text-gray-700">Google로 로그인</Text>
      </TouchableOpacity>

      <TouchableOpacity
        onPress={handleAppleSignIn}
        className="bg-black rounded-xl py-4 mb-6 items-center"
      >
        <Text className="font-semibold text-white">Apple로 로그인</Text>
      </TouchableOpacity>

      <View className="flex-row items-center mb-6">
        <View className="flex-1 h-px bg-gray-200" />
        <Text className="mx-4 text-gray-400">또는</Text>
        <View className="flex-1 h-px bg-gray-200" />
      </View>

      <TextInput
        value={email}
        onChangeText={setEmail}
        placeholder="이메일"
        keyboardType="email-address"
        autoCapitalize="none"
        className="border border-gray-300 rounded-xl px-4 py-3 mb-3"
      />
      <TextInput
        value={password}
        onChangeText={setPassword}
        placeholder="비밀번호"
        secureTextEntry
        className="border border-gray-300 rounded-xl px-4 py-3 mb-4"
      />

      <TouchableOpacity
        onPress={handleEmailSignIn}
        className="bg-indigo-500 rounded-xl py-4 items-center"
      >
        <Text className="font-semibold text-white">이메일로 로그인</Text>
      </TouchableOpacity>
    </View>
  );
}
```

**Step 3: Commit**

```bash
git add .
git commit -m "feat: implement sign-in screen with Google/Apple/Email"
```

---

## Week 2: 핵심 기능

---

### Task 6: 탭 네비게이션 기반 구조

**Files:**
- Create: `app/(tabs)/_layout.tsx`
- Create: `app/(tabs)/index.tsx` (홈)
- Create: `app/(tabs)/list.tsx` (목록)
- Create: `app/(tabs)/stats.tsx` (통계)
- Create: `app/(tabs)/settings.tsx` (설정)

**Step 1: 탭 레이아웃 생성**

```typescript
// app/(tabs)/_layout.tsx
import { Tabs } from "expo-router";
import { Home, List, BarChart2, Settings } from "lucide-react-native";

export default function TabsLayout() {
  return (
    <Tabs
      screenOptions={{
        tabBarActiveTintColor: "#6366f1",
        tabBarInactiveTintColor: "#9ca3af",
        headerShown: false,
      }}
    >
      <Tabs.Screen
        name="index"
        options={{
          title: "홈",
          tabBarIcon: ({ color, size }) => <Home color={color} size={size} />,
        }}
      />
      <Tabs.Screen
        name="list"
        options={{
          title: "목록",
          tabBarIcon: ({ color, size }) => <List color={color} size={size} />,
        }}
      />
      <Tabs.Screen
        name="stats"
        options={{
          title: "통계",
          tabBarIcon: ({ color, size }) => <BarChart2 color={color} size={size} />,
        }}
      />
      <Tabs.Screen
        name="settings"
        options={{
          title: "설정",
          tabBarIcon: ({ color, size }) => <Settings color={color} size={size} />,
        }}
      />
    </Tabs>
  );
}
```

**Step 2: lucide-react-native 설치**

```bash
npx expo install lucide-react-native
```

**Step 3: 각 탭 placeholder 생성**

```typescript
// app/(tabs)/index.tsx
import { View, Text } from "react-native";
export default function HomeScreen() {
  return (
    <View className="flex-1 items-center justify-center">
      <Text>홈</Text>
    </View>
  );
}
```

(list, stats, settings도 동일 패턴으로 생성)

**Step 4: Commit**

```bash
git add .
git commit -m "feat: add tab navigation structure"
```

---

### Task 7: TanStack Query + Zustand 설정

**Files:**
- Create: `lib/queryClient.ts`
- Create: `store/useStore.ts`
- Modify: `app/_layout.tsx`

**Step 1: 패키지 설치**

```bash
npx expo install @tanstack/react-query zustand react-native-mmkv
```

**Step 2: lib/queryClient.ts 생성**

```typescript
import { QueryClient } from "@tanstack/react-query";

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5, // 5분
      retry: 2,
    },
  },
});
```

**Step 3: store/useStore.ts 생성**

```typescript
import { create } from "zustand";
import { MMKV } from "react-native-mmkv";

const storage = new MMKV();

interface AppState {
  currency: string;
  exchangeRate: number; // KRW per 1 USD
  isAdFree: boolean;
  setCurrency: (currency: string) => void;
  setExchangeRate: (rate: number) => void;
  setAdFree: (adFree: boolean) => void;
}

export const useStore = create<AppState>((set) => ({
  currency: storage.getString("currency") ?? "KRW",
  exchangeRate: Number(storage.getString("exchangeRate") ?? "1350"),
  isAdFree: storage.getBoolean("isAdFree") ?? false,
  setCurrency: (currency) => {
    storage.set("currency", currency);
    set({ currency });
  },
  setExchangeRate: (rate) => {
    storage.set("exchangeRate", String(rate));
    set({ exchangeRate: rate });
  },
  setAdFree: (adFree) => {
    storage.set("isAdFree", adFree);
    set({ isAdFree: adFree });
  },
}));
```

**Step 4: _layout.tsx에 QueryClientProvider 추가**

```typescript
import { QueryClientProvider } from "@tanstack/react-query";
import { queryClient } from "../lib/queryClient";

// ClerkProvider 안에 QueryClientProvider 감싸기
<ClerkProvider ...>
  <QueryClientProvider client={queryClient}>
    <AuthGuard />
  </QueryClientProvider>
</ClerkProvider>
```

**Step 5: Commit**

```bash
git add .
git commit -m "feat: add TanStack Query + Zustand + MMKV state management"
```

---

### Task 8: 구독 데이터 훅 구현

**Files:**
- Create: `hooks/useSubscriptions.ts`
- Create: `hooks/usePresets.ts`
- Create: `types/subscription.ts`

**Step 1: types/subscription.ts 생성**

```typescript
export type BillingCycle = "monthly" | "yearly";
export type Category = "OTT" | "생활" | "업무" | "기타";

export interface PresetService {
  id: string;
  name: string;
  logo_url: string | null;
  category: Category;
  default_price: number;
  currency: string;
  billing_cycle: BillingCycle;
  cancel_url: string | null;
}

export interface Subscription {
  id: string;
  user_id: string;
  preset_id: string | null;
  name: string;
  logo_url: string | null;
  amount: number;
  currency: string;
  billing_cycle: BillingCycle;
  next_billing_date: string; // ISO date string
  category: Category | null;
  notify_d3: boolean;
  notify_d1: boolean;
  is_active: boolean;
  created_at: string;
}

export type CreateSubscriptionInput = Omit<Subscription, "id" | "user_id" | "created_at">;
```

**Step 2: hooks/useSubscriptions.ts 생성**

```typescript
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { useAuth } from "@clerk/clerk-expo";
import { supabase } from "../lib/supabase";
import { Subscription, CreateSubscriptionInput } from "../types/subscription";

export function useSubscriptions() {
  const { userId } = useAuth();

  return useQuery({
    queryKey: ["subscriptions", userId],
    queryFn: async () => {
      const { data, error } = await supabase
        .from("subscriptions")
        .select("*")
        .eq("user_id", userId!)
        .eq("is_active", true)
        .order("next_billing_date", { ascending: true });

      if (error) throw error;
      return data as Subscription[];
    },
    enabled: !!userId,
  });
}

export function useCreateSubscription() {
  const { userId } = useAuth();
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (input: CreateSubscriptionInput) => {
      const { data, error } = await supabase
        .from("subscriptions")
        .insert({ ...input, user_id: userId! })
        .select()
        .single();

      if (error) throw error;
      return data as Subscription;
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["subscriptions", userId] });
    },
  });
}

export function useDeleteSubscription() {
  const { userId } = useAuth();
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (id: string) => {
      const { error } = await supabase
        .from("subscriptions")
        .update({ is_active: false })
        .eq("id", id)
        .eq("user_id", userId!);

      if (error) throw error;
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["subscriptions", userId] });
    },
  });
}
```

**Step 3: hooks/usePresets.ts 생성**

```typescript
import { useQuery } from "@tanstack/react-query";
import { supabase } from "../lib/supabase";
import { PresetService } from "../types/subscription";

export function usePresets() {
  return useQuery({
    queryKey: ["presets"],
    queryFn: async () => {
      const { data, error } = await supabase
        .from("preset_services")
        .select("*")
        .order("category", { ascending: true });

      if (error) throw error;
      return data as PresetService[];
    },
    staleTime: Infinity, // 프리셋은 자주 바뀌지 않음
  });
}
```

**Step 4: Commit**

```bash
git add .
git commit -m "feat: add subscription data hooks with TanStack Query"
```

---

### Task 9: 홈 화면 구현

**Files:**
- Modify: `app/(tabs)/index.tsx`
- Create: `components/SubscriptionCard.tsx`

**Step 1: SubscriptionCard 컴포넌트 생성**

```typescript
// components/SubscriptionCard.tsx
import { View, Text, TouchableOpacity } from "react-native";
import { Subscription } from "../types/subscription";
import { differenceInDays, format, parseISO } from "date-fns";
import { ko } from "date-fns/locale";

interface Props {
  subscription: Subscription;
  onPress?: () => void;
}

export function SubscriptionCard({ subscription, onPress }: Props) {
  const daysLeft = differenceInDays(parseISO(subscription.next_billing_date), new Date());
  const isUrgent = daysLeft <= 3;

  return (
    <TouchableOpacity
      onPress={onPress}
      className={`bg-white rounded-2xl p-4 mb-3 shadow-sm ${isUrgent ? "border border-red-200" : ""}`}
    >
      <View className="flex-row justify-between items-center">
        <View className="flex-1">
          <Text className="font-semibold text-gray-900 text-base">{subscription.name}</Text>
          <Text className="text-gray-500 text-sm mt-1">
            {format(parseISO(subscription.next_billing_date), "M월 d일", { locale: ko })} 결제
          </Text>
        </View>
        <View className="items-end">
          <Text className="font-bold text-gray-900">
            ₩{subscription.amount.toLocaleString()}
          </Text>
          {isUrgent && (
            <Text className="text-red-500 text-xs mt-1">D-{daysLeft}</Text>
          )}
        </View>
      </View>
    </TouchableOpacity>
  );
}
```

**Step 2: 패키지 설치**

```bash
npx expo install date-fns
```

**Step 3: 홈 화면 구현**

```typescript
// app/(tabs)/index.tsx
import { View, Text, ScrollView } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { useSubscriptions } from "../../hooks/useSubscriptions";
import { SubscriptionCard } from "../../components/SubscriptionCard";
import { parseISO, isThisMonth } from "date-fns";

export default function HomeScreen() {
  const { data: subscriptions = [], isLoading } = useSubscriptions();

  const thisMonthSubs = subscriptions.filter((s) =>
    isThisMonth(parseISO(s.next_billing_date))
  );
  const totalAmount = thisMonthSubs.reduce((sum, s) => sum + s.amount, 0);

  return (
    <SafeAreaView className="flex-1 bg-gray-50">
      <ScrollView className="flex-1 px-4">
        <Text className="text-2xl font-bold text-gray-900 mt-6 mb-2">이번 달 구독</Text>

        {/* 총 금액 카드 */}
        <View className="bg-indigo-500 rounded-2xl p-6 mb-6">
          <Text className="text-indigo-100 text-sm">이번 달 총 지출</Text>
          <Text className="text-white text-4xl font-bold mt-2">
            ₩{totalAmount.toLocaleString()}
          </Text>
          <Text className="text-indigo-200 text-sm mt-1">{thisMonthSubs.length}개 서비스</Text>
        </View>

        {/* 결제 예정 목록 */}
        <Text className="text-lg font-semibold text-gray-900 mb-3">결제 예정</Text>
        {isLoading ? (
          <Text className="text-gray-400 text-center py-8">불러오는 중...</Text>
        ) : thisMonthSubs.length === 0 ? (
          <Text className="text-gray-400 text-center py-8">이번 달 결제 예정 구독이 없습니다</Text>
        ) : (
          thisMonthSubs.map((sub) => (
            <SubscriptionCard key={sub.id} subscription={sub} />
          ))
        )}
      </ScrollView>
    </SafeAreaView>
  );
}
```

**Step 4: Commit**

```bash
git add .
git commit -m "feat: implement home screen with monthly summary"
```

---

### Task 10: 구독 목록 + 추가 화면

**Files:**
- Modify: `app/(tabs)/list.tsx`
- Create: `app/add-subscription.tsx`
- Create: `components/PresetSelector.tsx`

**Step 1: add-subscription 화면 생성**

```typescript
// app/add-subscription.tsx
import { View, Text, TextInput, TouchableOpacity, ScrollView, Alert } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { useForm, Controller } from "react-hook-form";
import { z } from "zod";
import { zodResolver } from "@hookform/resolvers/zod";
import { useCreateSubscription } from "../hooks/useSubscriptions";
import { usePresets } from "../hooks/usePresets";
import { useRouter } from "expo-router";
import { addMonths, format } from "date-fns";

// npm install @hookform/resolvers zod
const schema = z.object({
  name: z.string().min(1, "이름을 입력하세요"),
  amount: z.string().min(1, "금액을 입력하세요"),
  next_billing_date: z.string().min(1, "결제일을 입력하세요"),
  billing_cycle: z.enum(["monthly", "yearly"]),
  category: z.string().optional(),
  notify_d3: z.boolean(),
  notify_d1: z.boolean(),
});

type FormData = z.infer<typeof schema>;

export default function AddSubscriptionScreen() {
  const router = useRouter();
  const createSubscription = useCreateSubscription();
  const { data: presets = [] } = usePresets();

  const { control, handleSubmit, setValue, formState: { errors } } = useForm<FormData>({
    resolver: zodResolver(schema),
    defaultValues: {
      billing_cycle: "monthly",
      notify_d3: true,
      notify_d1: true,
      next_billing_date: format(addMonths(new Date(), 1), "yyyy-MM-dd"),
    },
  });

  const onSubmit = async (data: FormData) => {
    try {
      await createSubscription.mutateAsync({
        name: data.name,
        amount: Number(data.amount),
        currency: "KRW",
        billing_cycle: data.billing_cycle,
        next_billing_date: data.next_billing_date,
        category: (data.category as any) ?? null,
        notify_d3: data.notify_d3,
        notify_d1: data.notify_d1,
        is_active: true,
        logo_url: null,
        preset_id: null,
      });
      router.back();
    } catch (err) {
      Alert.alert("오류", "구독 추가에 실패했습니다.");
    }
  };

  return (
    <SafeAreaView className="flex-1 bg-white">
      <ScrollView className="flex-1 px-4">
        <Text className="text-2xl font-bold mt-6 mb-6">구독 추가</Text>

        {/* 프리셋 선택 */}
        <Text className="text-gray-700 font-medium mb-2">빠른 선택</Text>
        <ScrollView horizontal showsHorizontalScrollIndicator={false} className="mb-6">
          {presets.slice(0, 8).map((preset) => (
            <TouchableOpacity
              key={preset.id}
              onPress={() => {
                setValue("name", preset.name);
                setValue("amount", String(preset.default_price));
                setValue("billing_cycle", preset.billing_cycle);
              }}
              className="bg-gray-100 rounded-xl px-4 py-2 mr-2"
            >
              <Text className="text-sm font-medium text-gray-700">{preset.name}</Text>
            </TouchableOpacity>
          ))}
        </ScrollView>

        {/* 서비스명 */}
        <Text className="text-gray-700 font-medium mb-1">서비스명</Text>
        <Controller
          control={control}
          name="name"
          render={({ field: { value, onChange } }) => (
            <TextInput
              value={value}
              onChangeText={onChange}
              placeholder="예: 넷플릭스"
              className="border border-gray-300 rounded-xl px-4 py-3 mb-4"
            />
          )}
        />

        {/* 금액 */}
        <Text className="text-gray-700 font-medium mb-1">금액 (원)</Text>
        <Controller
          control={control}
          name="amount"
          render={({ field: { value, onChange } }) => (
            <TextInput
              value={value}
              onChangeText={onChange}
              placeholder="17000"
              keyboardType="numeric"
              className="border border-gray-300 rounded-xl px-4 py-3 mb-4"
            />
          )}
        />

        {/* 다음 결제일 */}
        <Text className="text-gray-700 font-medium mb-1">다음 결제일 (YYYY-MM-DD)</Text>
        <Controller
          control={control}
          name="next_billing_date"
          render={({ field: { value, onChange } }) => (
            <TextInput
              value={value}
              onChangeText={onChange}
              placeholder="2026-03-01"
              className="border border-gray-300 rounded-xl px-4 py-3 mb-6"
            />
          )}
        />

        <TouchableOpacity
          onPress={handleSubmit(onSubmit)}
          className="bg-indigo-500 rounded-xl py-4 items-center"
        >
          <Text className="text-white font-bold text-base">저장</Text>
        </TouchableOpacity>
      </ScrollView>
    </SafeAreaView>
  );
}
```

**Step 2: 패키지 설치**

```bash
npx expo install zod @hookform/resolvers
```

**Step 3: 구독 목록 화면 구현**

```typescript
// app/(tabs)/list.tsx
import { View, Text, TouchableOpacity } from "react-native";
import { FlashList } from "@shopify/flash-list";
import { SafeAreaView } from "react-native-safe-area-context";
import { Plus } from "lucide-react-native";
import { useRouter } from "expo-router";
import { useSubscriptions, useDeleteSubscription } from "../../hooks/useSubscriptions";
import { SubscriptionCard } from "../../components/SubscriptionCard";

// npx expo install @shopify/flash-list
export default function ListScreen() {
  const router = useRouter();
  const { data: subscriptions = [], isLoading } = useSubscriptions();
  const deleteSubscription = useDeleteSubscription();

  return (
    <SafeAreaView className="flex-1 bg-gray-50">
      <View className="flex-row justify-between items-center px-4 pt-6 pb-4">
        <Text className="text-2xl font-bold text-gray-900">내 구독</Text>
        <TouchableOpacity
          onPress={() => router.push("/add-subscription")}
          className="bg-indigo-500 rounded-full w-10 h-10 items-center justify-center"
        >
          <Plus color="white" size={20} />
        </TouchableOpacity>
      </View>

      <FlashList
        data={subscriptions}
        estimatedItemSize={80}
        contentContainerStyle={{ paddingHorizontal: 16 }}
        renderItem={({ item }) => (
          <SubscriptionCard
            subscription={item}
            onPress={() => {}} // TODO: 상세 화면
          />
        )}
        ListEmptyComponent={
          <View className="items-center py-16">
            <Text className="text-gray-400 text-base">구독이 없습니다</Text>
            <Text className="text-gray-400 text-sm mt-1">+ 버튼을 눌러 추가하세요</Text>
          </View>
        }
      />
    </SafeAreaView>
  );
}
```

**Step 4: Commit**

```bash
git add .
git commit -m "feat: implement subscription list and add screens"
```

---

## Week 3: 부가 기능

---

### Task 11: 통계 화면 구현

**Files:**
- Modify: `app/(tabs)/stats.tsx`
- Create: `components/MonthlyChart.tsx`

**Step 1: victory-native 설치**

```bash
npx expo install victory-native react-native-svg
```

**Step 2: 통계 화면 구현**

```typescript
// app/(tabs)/stats.tsx
import { View, Text, ScrollView } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { VictoryPie } from "victory-native";
import { useSubscriptions } from "../../hooks/useSubscriptions";
import { Category } from "../../types/subscription";

const CATEGORY_COLORS: Record<string, string> = {
  OTT: "#6366f1",
  생활: "#22c55e",
  업무: "#f59e0b",
  기타: "#94a3b8",
};

export default function StatsScreen() {
  const { data: subscriptions = [] } = useSubscriptions();

  const monthlyTotal = subscriptions.reduce((sum, s) => {
    const amount = s.billing_cycle === "yearly" ? s.amount / 12 : s.amount;
    return sum + amount;
  }, 0);

  const yearlyTotal = monthlyTotal * 12;

  // 카테고리별 집계
  const categoryData = Object.entries(
    subscriptions.reduce<Record<string, number>>((acc, s) => {
      const cat = s.category ?? "기타";
      const amount = s.billing_cycle === "yearly" ? s.amount / 12 : s.amount;
      acc[cat] = (acc[cat] ?? 0) + amount;
      return acc;
    }, {})
  ).map(([x, y]) => ({ x, y }));

  return (
    <SafeAreaView className="flex-1 bg-gray-50">
      <ScrollView className="flex-1 px-4">
        <Text className="text-2xl font-bold text-gray-900 mt-6 mb-6">지출 통계</Text>

        {/* 월간/연간 요약 */}
        <View className="flex-row gap-3 mb-6">
          <View className="flex-1 bg-white rounded-2xl p-4 shadow-sm">
            <Text className="text-gray-500 text-sm">월 평균</Text>
            <Text className="text-xl font-bold text-gray-900 mt-1">
              ₩{Math.round(monthlyTotal).toLocaleString()}
            </Text>
          </View>
          <View className="flex-1 bg-white rounded-2xl p-4 shadow-sm">
            <Text className="text-gray-500 text-sm">연간 예상</Text>
            <Text className="text-xl font-bold text-gray-900 mt-1">
              ₩{Math.round(yearlyTotal).toLocaleString()}
            </Text>
          </View>
        </View>

        {/* 카테고리 파이 차트 */}
        {categoryData.length > 0 && (
          <View className="bg-white rounded-2xl p-4 shadow-sm items-center">
            <Text className="text-gray-700 font-semibold mb-4">카테고리별 지출</Text>
            <VictoryPie
              data={categoryData}
              width={280}
              height={280}
              colorScale={categoryData.map((d) => CATEGORY_COLORS[d.x] ?? "#94a3b8")}
              labels={({ datum }) => `${datum.x}\n₩${Math.round(datum.y).toLocaleString()}`}
              style={{ labels: { fontSize: 11 } }}
            />
          </View>
        )}
      </ScrollView>
    </SafeAreaView>
  );
}
```

**Step 3: Commit**

```bash
git add .
git commit -m "feat: implement stats screen with pie chart"
```

---

### Task 12: 환율 API 연동

**Files:**
- Create: `hooks/useExchangeRate.ts`

**Step 1: useExchangeRate 훅 생성**

```typescript
// hooks/useExchangeRate.ts
import { useEffect } from "react";
import { useStore } from "../store/useStore";

const EXCHANGE_RATE_API = "https://open.er-api.com/v6/latest/USD";

export function useExchangeRate() {
  const { setExchangeRate, exchangeRate } = useStore();

  useEffect(() => {
    async function fetchRate() {
      try {
        const res = await fetch(EXCHANGE_RATE_API);
        const data = await res.json();
        if (data.result === "success" && data.rates?.KRW) {
          setExchangeRate(data.rates.KRW);
        }
      } catch {
        // MMKV에 캐싱된 마지막 환율 사용 (store default)
        console.log("환율 fetch 실패, 캐시 사용");
      }
    }
    fetchRate();
  }, []);

  return exchangeRate;
}
```

**Step 2: _layout.tsx에서 앱 시작 시 환율 fetch**

```typescript
// app/_layout.tsx에 추가
import { useExchangeRate } from "../hooks/useExchangeRate";

function AppInitializer() {
  useExchangeRate(); // 앱 시작 시 환율 가져오기
  return null;
}
```

**Step 3: Commit**

```bash
git add .
git commit -m "feat: add exchange rate fetch with MMKV caching"
```

---

### Task 13: 푸시 알림 설정 (Expo)

**Files:**
- Create: `lib/notifications.ts`
- Create: `supabase/functions/send-notifications/index.ts`

**Step 1: Expo 알림 패키지 설치**

```bash
npx expo install expo-notifications expo-device
```

**Step 2: lib/notifications.ts 생성**

```typescript
import * as Notifications from "expo-notifications";
import * as Device from "expo-device";
import { Platform } from "react-native";
import { supabase } from "./supabase";

Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: false,
  }),
});

export async function registerForPushNotificationsAsync(): Promise<string | null> {
  if (!Device.isDevice) return null;

  const { status: existingStatus } = await Notifications.getPermissionsAsync();
  let finalStatus = existingStatus;

  if (existingStatus !== "granted") {
    const { status } = await Notifications.requestPermissionsAsync();
    finalStatus = status;
  }

  if (finalStatus !== "granted") return null;

  if (Platform.OS === "android") {
    Notifications.setNotificationChannelAsync("default", {
      name: "default",
      importance: Notifications.AndroidImportance.MAX,
    });
  }

  const token = (await Notifications.getExpoPushTokenAsync()).data;
  return token;
}

export async function savePushToken(userId: string, token: string) {
  // users 테이블에 push_token 저장
  await supabase
    .from("users")
    .upsert({ id: userId, push_token: token }, { onConflict: "id" });
}
```

**Step 3: Supabase Edge Function 생성 (알림 스케줄러)**

```typescript
// supabase/functions/send-notifications/index.ts
import { serve } from "https://deno.land/std@0.177.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

serve(async () => {
  const supabase = createClient(
    Deno.env.get("SUPABASE_URL")!,
    Deno.env.get("SUPABASE_SERVICE_ROLE_KEY")!
  );

  const today = new Date();
  const d3 = new Date(today);
  d3.setDate(today.getDate() + 3);
  const d1 = new Date(today);
  d1.setDate(today.getDate() + 1);

  const formatDate = (d: Date) => d.toISOString().split("T")[0];

  // D-3 알림 대상
  const { data: d3Subs } = await supabase
    .from("subscriptions")
    .select("*, users(push_token)")
    .eq("next_billing_date", formatDate(d3))
    .eq("notify_d3", true)
    .eq("is_active", true);

  // D-1 알림 대상
  const { data: d1Subs } = await supabase
    .from("subscriptions")
    .select("*, users(push_token)")
    .eq("next_billing_date", formatDate(d1))
    .eq("notify_d1", true)
    .eq("is_active", true);

  const messages = [
    ...(d3Subs ?? []).map((sub: any) => ({
      to: sub.users?.push_token,
      title: "💳 결제 3일 전",
      body: `${sub.name} ₩${sub.amount.toLocaleString()} 결제가 3일 후입니다`,
      subscriptionId: sub.id,
      type: "d3",
    })),
    ...(d1Subs ?? []).map((sub: any) => ({
      to: sub.users?.push_token,
      title: "⚠️ 내일 결제",
      body: `${sub.name} ₩${sub.amount.toLocaleString()} 결제가 내일입니다`,
      subscriptionId: sub.id,
      type: "d1",
    })),
  ].filter((m) => m.to);

  // Expo Push API 호출
  if (messages.length > 0) {
    await fetch("https://exp.host/--/api/v2/push/send", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(messages.map(({ subscriptionId, type, ...m }) => m)),
    });

    // 알림 로그 기록
    for (const msg of messages) {
      await supabase.from("notification_logs").insert({
        subscription_id: msg.subscriptionId,
        type: msg.type,
      });
    }
  }

  return new Response(JSON.stringify({ sent: messages.length }), {
    headers: { "Content-Type": "application/json" },
  });
});
```

**Step 4: Edge Function 배포**

```bash
npx supabase functions deploy send-notifications
```

**Step 5: GitHub Actions로 매일 오전 9시 트리거**

```yaml
# .github/workflows/notifications.yml
name: Send Notifications
on:
  schedule:
    - cron: "0 0 * * *" # UTC 00:00 = KST 09:00
jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger Edge Function
        run: |
          curl -X POST ${{ secrets.SUPABASE_FUNCTION_URL }}/send-notifications \
            -H "Authorization: Bearer ${{ secrets.SUPABASE_ANON_KEY }}"
```

**Step 6: Commit**

```bash
git add .
git commit -m "feat: add push notifications with Supabase Edge Function"
```

---

## Week 4: 마무리

---

### Task 14: 설정 화면 + Formspree 피드백

**Files:**
- Modify: `app/(tabs)/settings.tsx`

**Step 1: 설정 화면 구현**

```typescript
// app/(tabs)/settings.tsx
import { View, Text, TouchableOpacity, Switch, Linking, Alert } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { useAuth, useUser } from "@clerk/clerk-expo";
import { useStore } from "../../store/useStore";

const FORMSPREE_FEEDBACK_URL = "https://formspree.io/f/YOUR_FORM_ID"; // Formspree 폼 URL

export default function SettingsScreen() {
  const { signOut } = useAuth();
  const { user } = useUser();
  const { isAdFree } = useStore();

  const openFeedback = () => {
    Linking.openURL(FORMSPREE_FEEDBACK_URL);
  };

  const openAddServiceRequest = () => {
    Linking.openURL(FORMSPREE_FEEDBACK_URL + "?type=service-request");
  };

  return (
    <SafeAreaView className="flex-1 bg-gray-50">
      <Text className="text-2xl font-bold text-gray-900 px-4 mt-6 mb-6">설정</Text>

      {/* 프로필 */}
      <View className="bg-white mx-4 rounded-2xl p-4 mb-4 shadow-sm">
        <Text className="text-gray-500 text-sm mb-1">로그인 계정</Text>
        <Text className="font-semibold text-gray-900">
          {user?.primaryEmailAddress?.emailAddress}
        </Text>
      </View>

      {/* 광고 제거 */}
      {!isAdFree && (
        <TouchableOpacity className="bg-indigo-50 mx-4 rounded-2xl p-4 mb-4 border border-indigo-200">
          <Text className="font-bold text-indigo-600 text-base">광고 제거 - ₩4,900</Text>
          <Text className="text-indigo-400 text-sm mt-1">한 번만 결제하고 광고 없이 사용</Text>
        </TouchableOpacity>
      )}

      {/* 메뉴 항목들 */}
      <View className="bg-white mx-4 rounded-2xl shadow-sm mb-4">
        <TouchableOpacity
          onPress={openFeedback}
          className="px-4 py-4 border-b border-gray-100"
        >
          <Text className="text-gray-700">피드백 보내기</Text>
        </TouchableOpacity>
        <TouchableOpacity
          onPress={openAddServiceRequest}
          className="px-4 py-4"
        >
          <Text className="text-gray-700">서비스 추가 요청</Text>
        </TouchableOpacity>
      </View>

      {/* 로그아웃 */}
      <TouchableOpacity
        onPress={() => signOut()}
        className="bg-white mx-4 rounded-2xl p-4 shadow-sm"
      >
        <Text className="text-red-500 font-medium text-center">로그아웃</Text>
      </TouchableOpacity>
    </SafeAreaView>
  );
}
```

**Step 2: Commit**

```bash
git add .
git commit -m "feat: implement settings screen with Formspree feedback"
```

---

### Task 15: Google AdMob 광고 연동

**Files:**
- Create: `components/BannerAd.tsx`
- Modify: `app/(tabs)/index.tsx` (광고 배너 추가)

**Step 1: expo-ads-admob 설치**

```bash
npx expo install react-native-google-mobile-ads
```

**Step 2: app.json에 AdMob 설정 추가**

```json
{
  "expo": {
    "plugins": [
      [
        "react-native-google-mobile-ads",
        {
          "androidAppId": "ca-app-pub-XXXXXXXX~XXXXXXXX",
          "iosAppId": "ca-app-pub-XXXXXXXX~XXXXXXXX"
        }
      ]
    ]
  }
}
```

**Step 3: components/BannerAd.tsx 생성**

```typescript
import { BannerAd, BannerAdSize, TestIds } from "react-native-google-mobile-ads";
import { useStore } from "../store/useStore";
import { View } from "react-native";

const AD_UNIT_ID = __DEV__
  ? TestIds.BANNER
  : "ca-app-pub-XXXXXXXX/XXXXXXXX"; // 실제 광고 단위 ID

export function SubscriptionBannerAd() {
  const { isAdFree } = useStore();

  if (isAdFree) return null;

  return (
    <View className="items-center my-2">
      <BannerAd unitId={AD_UNIT_ID} size={BannerAdSize.BANNER} />
    </View>
  );
}
```

**Step 4: 홈 화면에 광고 배너 추가**

```typescript
// app/(tabs)/index.tsx 하단에 추가
import { SubscriptionBannerAd } from "../../components/BannerAd";

// ScrollView 최하단에 추가
<SubscriptionBannerAd />
```

**Step 5: Commit**

```bash
git add .
git commit -m "feat: add Google AdMob banner ad"
```

---

### Task 16: Sentry 에러 모니터링

**Files:**
- Modify: `app/_layout.tsx`
- Modify: `app.json`

**Step 1: Sentry 설치**

```bash
npx expo install @sentry/react-native
npx sentry-wizard -i reactNative -p ios android
```

**Step 2: app.json에 Sentry 플러그인 추가**

```json
{
  "plugins": [
    "@sentry/react-native/expo"
  ]
}
```

**Step 3: _layout.tsx에 Sentry 초기화 추가**

```typescript
import * as Sentry from "@sentry/react-native";

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
  environment: __DEV__ ? "development" : "production",
});
```

**Step 4: Commit**

```bash
git add .
git commit -m "feat: add Sentry error monitoring"
```

---

### Task 17: EAS Build 설정 및 배포

**Files:**
- Create: `eas.json`

**Step 1: EAS CLI 설치 및 로그인**

```bash
npm install -g eas-cli
eas login
eas build:configure
```

**Step 2: eas.json 확인 및 수정**

```json
{
  "cli": {
    "version": ">= 5.0.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "ios": { "simulator": true }
    },
    "production": {
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {
      "ios": {
        "appleId": "your-apple-id@email.com",
        "ascAppId": "YOUR_APP_STORE_CONNECT_APP_ID",
        "appleTeamId": "YOUR_APPLE_TEAM_ID"
      },
      "android": {
        "serviceAccountKeyPath": "./google-service-account.json"
      }
    }
  }
}
```

**Step 3: 프로덕션 빌드**

```bash
# iOS 빌드
eas build --platform ios --profile production

# Android 빌드
eas build --platform android --profile production
```

**Step 4: 스토어 제출**

```bash
# App Store 제출
eas submit --platform ios --latest

# Play Store 제출
eas submit --platform android --latest
```

**Step 5: Commit**

```bash
git add eas.json
git commit -m "chore: add EAS Build configuration for App Store and Play Store"
```

---

## 체크리스트

### 배포 전 필수 확인
- [ ] Apple Developer Program 가입 완료 ($99/년)
- [ ] Google Play Console 계정 생성 ($25)
- [ ] Clerk 대시보드에서 Google OAuth 설정
- [ ] Clerk 대시보드에서 Apple Sign in 설정
- [ ] Supabase 프로젝트 생성 및 SQL 실행
- [ ] AdMob 앱 등록 및 광고 단위 ID 발급
- [ ] Formspree 폼 생성 및 URL 교체
- [ ] Sentry 프로젝트 생성 및 DSN 설정
- [ ] ExchangeRate-API 키 발급 (무료 티어 사용 가능)
- [ ] 환경변수 (.env.local) 설정 완료
- [ ] GitHub Actions secrets 설정 (알림 스케줄러용)

### App Store 심사 대비
- [ ] Privacy Policy URL 준비
- [ ] Apple Sign in 구현 확인 (Google 로그인 있으면 필수)
- [ ] 앱 스크린샷 준비 (iPhone 6.5", 5.5" 필수)
- [ ] 앱 아이콘 (1024x1024)
- [ ] 테스트 계정 정보 준비 (심사팀용)
