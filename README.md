import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { ArrowRight } from "lucide-react";

export default function ClarionCampaignPresentation() {
  return (
    <div className="grid gap-6 p-6 max-w-4xl mx-auto">
      <Card>
        <CardContent className="p-6">
          <h1 className="text-2xl font-bold mb-2">Fix Faster: Simplifying Repair Requests</h1>
          <p className="text-base">Campaign to boost use of Clarion's online repairs system. 6-week pilot with scalable rollout.</p>
        </CardContent>
      </Card>

      <Card>
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">Why This Matters</h2>
          <ul className="list-disc pl-5 space-y-1">
            <li>Reduce service delays and call-centre load.</li>
            <li>Improve resident satisfaction and trust.</li>
            <li>Encourage digital self-service using brand values.</li>
          </ul>
        </CardContent>
      </Card>

      <Card>
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">Target Audience</h2>
          <ul className="list-disc pl-5 space-y-1">
            <li>Digitally active Clarion residents (25–55)</li>
            <li>Segment by region, digital confidence, and behaviour</li>
            <li>Stakeholders and local authority partners via LinkedIn</li>
          </ul>
        </CardContent>
      </Card>

      <Card>
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">Key Messages & Tone</h2>
          <ul className="list-disc pl-5 space-y-1">
            <li>Simple, helpful, human messaging</li>
            <li>Resident-first language: “Fix it online in 3 steps”</li>
            <li>Use resident voices and everyday tone</li>
          </ul>
        </CardContent>
      </Card>

      <Card>
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">Organic Social Plan</h2>
          <ul className="list-disc pl-5 space-y-1">
            <li>How-to videos, infographics, testimonials</li>
            <li>Maintenance tips: “Maintenance Monday”</li>
            <li>Spotlight staff & Community Inspectors</li>
          </ul>
        </CardContent>
      </Card>

      <Card>
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">Paid Social Strategy</h2>
          <ul className="list-disc pl-5 space-y-1">
            <li>Carousel/video ads on Facebook & Instagram</li>
            <li>Retarget site visitors who don’t convert</li>
            <li>Modest daily spend, adjusted by performance</li>
          </ul>
        </CardContent>
      </Card>

      <Card>
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">Engagement & Incentives</h2>
          <ul className="list-disc pl-5 space-y-1">
            <li>#FixItWithClarion hashtag & polls</li>
            <li>Incentivise with monthly voucher draws</li>
            <li>Run Q&As, gather feedback via Stories</li>
          </ul>
        </CardContent>
      </Card>

      <Card>
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">Measurement & KPIs</h2>
          <ul className="list-disc pl-5 space-y-1">
            <li>Increase in online repair requests</li>
            <li>Higher social engagement & sentiment</li>
            <li>Drop in repair-related call volumes</li>
            <li>Weekly dashboards, bi-weekly review</li>
          </ul>
        </CardContent>
      </Card>

      <Card>
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">Risks & Mitigations</h2>
          <ul className="list-disc pl-5 space-y-1">
            <li>Digital divide → Add support guides</li>
            <li>Confusion → FAQ & walkthrough content</li>
            <li>Complaints → Active moderation & response</li>
          </ul>
        </CardContent>
      </Card>

      <Card>
        <CardContent className="p-6 text-center">
          <h2 className="text-xl font-semibold mb-2">Conclusion & Next Steps</h2>
          <p className="mb-2">Launch a 6-week pilot using organic + paid content. Adjust strategy with resident feedback, then scale group-wide.</p>
          <Button className="mt-2">Start Pilot Campaign <ArrowRight className="ml-2 h-4 w-4" /></Button>
        </CardContent>
      </Card>
    </div>
  );
}
