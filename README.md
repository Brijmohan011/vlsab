from reportlab.lib.pagesizes import landscape, A4
from reportlab.platypus import (
    SimpleDocTemplate, Paragraph, Spacer, PageBreak, Table, TableStyle,
    KeepTogether
)
from reportlab.lib import colors
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.lib.enums import TA_CENTER, TA_LEFT
from reportlab.lib.units import mm
from reportlab.pdfbase.ttfonts import TTFont
from reportlab.pdfbase import pdfmetrics
import os

out_pdf = "/mnt/data/Design_and_Development_of_Drone_Presentation.pdf"
W, H = landscape(A4)
navy = colors.HexColor("#162B46")
blue = colors.HexColor("#2A699F")
teal = colors.HexColor("#2C8C91")
pale = colors.HexColor("#EFF5F8")
ink = colors.HexColor("#2A343F")
grey = colors.HexColor("#64707C")
gold = colors.HexColor("#DCA749")
white = colors.white

styles = getSampleStyleSheet()
styles.add(ParagraphStyle(
    name="CoverTitle", parent=styles["Title"], fontName="Helvetica-Bold",
    fontSize=30, leading=36, textColor=white, alignment=TA_LEFT, spaceAfter=10
))
styles.add(ParagraphStyle(
    name="SlideTitle", parent=styles["Heading1"], fontName="Helvetica-Bold",
    fontSize=24, leading=28, textColor=navy, spaceAfter=7
))
styles.add(ParagraphStyle(
    name="BodyCustom", parent=styles["BodyText"], fontName="Helvetica",
    fontSize=16, leading=23, textColor=ink, spaceAfter=10
))
styles.add(ParagraphStyle(
    name="SmallCustom", parent=styles["BodyText"], fontName="Helvetica",
    fontSize=10, leading=14, textColor=grey
))
styles.add(ParagraphStyle(
    name="CardTitle", parent=styles["Heading3"], fontName="Helvetica-Bold",
    fontSize=15, leading=18, textColor=teal, spaceAfter=5
))
styles.add(ParagraphStyle(
    name="CardBody", parent=styles["BodyText"], fontName="Helvetica",
    fontSize=12, leading=17, textColor=ink
))
styles.add(ParagraphStyle(
    name="TableHead", parent=styles["BodyText"], fontName="Helvetica-Bold",
    fontSize=11, leading=13, textColor=white
))
styles.add(ParagraphStyle(
    name="TableBody", parent=styles["BodyText"], fontName="Helvetica",
    fontSize=10, leading=13, textColor=ink
))
styles.add(ParagraphStyle(
    name="CoverSub", parent=styles["BodyText"], fontName="Helvetica",
    fontSize=17, leading=22, textColor=colors.HexColor("#C3D8E8")
))
styles.add(ParagraphStyle(
    name="Member", parent=styles["BodyText"], fontName="Helvetica",
    fontSize=13, leading=19, textColor=white
))

def P(txt, style="BodyCustom"):
    return Paragraph(txt, styles[style])

def bullets(items):
    return [Paragraph("•&nbsp;&nbsp;" + x, styles["BodyCustom"]) for x in items]

def header_footer(canvas, doc):
    page = doc.page
    if page == 1:
        return
    canvas.saveState()
    canvas.setFillColor(navy)
    canvas.rect(0, H-9*mm, W, 9*mm, fill=1, stroke=0)
    canvas.setFillColor(teal)
    canvas.rect(18*mm, H-10.2*mm, 22*mm, 1.2*mm, fill=1, stroke=0)
    canvas.setFont("Helvetica", 8)
    canvas.setFillColor(grey)
    canvas.drawString(18*mm, 8*mm, "DESIGN AND DEVELOPMENT OF DRONE")
    canvas.drawRightString(W-18*mm, 8*mm, f"{page:02d} / 15")
    canvas.restoreState()

story = []

# Slide 1 cover
cover_data = [
    [P("DESIGN AND<br/>DEVELOPMENT<br/>OF DRONE", "CoverTitle")],
    [P("Project Presentation", "CoverSub")],
    [Spacer(1, 10*mm)],
    [P("<b>Rajkiya Engineering College, Banda</b>", "CoverSub")],
    [Spacer(1, 6*mm)],
    [P("<font color='#DCA749'><b>PROJECT MEMBERS</b></font>", "Member")],
    [P("Prateek Yadav&nbsp;&nbsp; (26257)<br/>Shivam Singh&nbsp;&nbsp; (26258)<br/>Abhishek&nbsp;&nbsp; (26252)<br/>Aman Shukla&nbsp;&nbsp; (26253)", "Member")]
]
cover_table = Table(cover_data, colWidths=[W-48*mm], rowHeights=[40*mm,15*mm,8*mm,15*mm,5*mm,9*mm,33*mm])
cover_table.setStyle(TableStyle([
    ("BACKGROUND",(0,0),(-1,-1),navy),
    ("LEFTPADDING",(0,0),(-1,-1),18*mm),
    ("RIGHTPADDING",(0,0),(-1,-1),18*mm),
    ("TOPPADDING",(0,0),(-1,-1),2*mm),
    ("BOTTOMPADDING",(0,0),(-1,-1),1*mm),
]))
story += [Spacer(1, 4*mm), cover_table, PageBreak()]

def add_slide(title, content):
    story.append(Spacer(1, 3*mm))
    story.append(P(title, "SlideTitle"))
    story.append(Table([[""]], colWidths=[22*mm], rowHeights=[1.5*mm],
                       style=TableStyle([("BACKGROUND",(0,0),(-1,-1),teal),("LINEBELOW",(0,0),(-1,-1),0,teal)])))
    story.append(Spacer(1, 7*mm))
    story.extend(content)
    story.append(PageBreak())

add_slide("INTRODUCTION TO DRONES", bullets([
    "A drone is an Unmanned Aerial Vehicle (UAV).",
    "It can fly without a human pilot sitting inside it.",
    "The pilot can control it remotely using a transmitter.",
    "Drones can carry cameras and sensors for different tasks."
]) + [Spacer(1,8*mm), P("<b>In simple words:</b> A drone is a flying machine that is controlled from the ground.", "BodyCustom")])

add_slide("APPLICATIONS OF DRONES", [
    Table([
        [P("AERIAL PHOTOGRAPHY","CardTitle"),P("SURVEILLANCE","CardTitle"),P("AGRICULTURE","CardTitle")],
        [P("Capturing photos and videos from the air.","CardBody"),P("Observing areas that are difficult to access.","CardBody"),P("Monitoring fields and supporting farm operations.","CardBody")],
        [P("MAPPING","CardTitle"),P("INSPECTION","CardTitle"),P("ADVANCED SENSORS","CardTitle")],
        [P("Collecting aerial views for mapping and surveys.","CardBody"),P("Checking structures and locations from above.","CardBody"),P("Using GPS, cameras and other sensors.","CardBody")]
    ], colWidths=[(W-42*mm)/3]*3, rowHeights=[12*mm,25*mm,12*mm,25*mm],
    style=TableStyle([
        ("BACKGROUND",(0,0),(-1,-1),pale),("BOX",(0,0),(-1,-1),0.6,colors.HexColor("#DCE6ED")),
        ("INNERGRID",(0,0),(-1,-1),0.5,colors.white),
        ("VALIGN",(0,0),(-1,-1),"TOP"),("LEFTPADDING",(0,0),(-1,-1),8*mm),
        ("RIGHTPADDING",(0,0),(-1,-1),6*mm),("TOPPADDING",(0,0),(-1,-1),4*mm)
    ]))
])

add_slide("BRIEF HISTORY OF DRONES", bullets([
    "Early unmanned aircraft were developed for military and experimental purposes.",
    "Radio-control technology made remote operation more practical.",
    "Improvements in batteries, sensors and electronics made compact drones possible.",
    "Today, drones are used in photography, agriculture, inspection and research."
]) + [Spacer(1,8*mm), P("The original project material includes a history section but does not list specific dates or milestones.", "SmallCustom")])

add_slide("MAIN COMPONENTS OF A DRONE", [
    Table([
        [P("<b>FLIGHT CONTROLLER</b><br/>Controls and stabilizes flight.","CardBody"),
         P("<b>BATTERY</b><br/>Supplies electrical power.","CardBody"),
         P("<b>BLDC MOTORS</b><br/>Rotate the propellers.","CardBody"),
         P("<b>ESC</b><br/>Controls motor speed.","CardBody")],
        [P("<b>PROPELLERS</b><br/>Generate thrust.","CardBody"),
         P("<b>TRANSMITTER</b><br/>Sends pilot commands.","CardBody"),
         P("<b>RECEIVER</b><br/>Receives radio commands.","CardBody"),
         P("<b>POWER CIRCUIT BOARD</b><br/>Distributes electrical power.","CardBody")]
    ], colWidths=[(W-42*mm)/4]*4, rowHeights=[42*mm,42*mm],
    style=TableStyle([
        ("BACKGROUND",(0,0),(-1,-1),pale),("BOX",(0,0),(-1,-1),0.6,colors.HexColor("#DCE6ED")),
        ("INNERGRID",(0,0),(-1,-1),1,white),("VALIGN",(0,0),(-1,-1),"MIDDLE"),
        ("LEFTPADDING",(0,0),(-1,-1),6*mm),("RIGHTPADDING",(0,0),(-1,-1),5*mm)
    ]))
])

add_slide("FLIGHT CONTROLLER", bullets([
    "The flight controller is the brain of the drone.",
    "It receives commands from the pilot and data from onboard sensors.",
    "It adjusts the RPM of individual motors to control movement.",
    "For example, a forward command is translated into suitable motor-speed changes."
]) + [Spacer(1,7*mm), P("<b>Project component:</b> DJI NAZA V2, 6-channel flight controller.", "BodyCustom")])

add_slide("BATTERY AND BATTERY CAPACITY", bullets([
    "The battery supplies electrical energy to the drone.",
    "Lithium-based batteries are commonly used because of their performance.",
    "Two common types are Lithium-ion and Lithium-polymer (LiPo).",
    "The project material specifies a 3S LiPo battery rated at 2200 mAh."
]) + [Spacer(1,4*mm), P("<b>Battery rating and capacity</b>", "CardTitle"),
      Table([[P("Type","TableHead"),P("Minimum voltage","TableHead"),P("Maximum voltage","TableHead")],
             [P("1S","TableBody"),P("3.7 V","TableBody"),P("4.2 V","TableBody")],
             [P("3S","TableBody"),P("11.1 V","TableBody"),P("12.6 V","TableBody")],
             [P("6S","TableBody"),P("22.2 V","TableBody"),P("25.2 V","TableBody")],
             [P("12S","TableBody"),P("44.4 V","TableBody"),P("50.4 V","TableBody")]],
            colWidths=[55*mm,65*mm,65*mm],
            style=TableStyle([("BACKGROUND",(0,0),(-1,0),navy),("ROWBACKGROUNDS",(0,1),(-1,-1),[pale,white]),
                              ("GRID",(0,0),(-1,-1),0.5,colors.HexColor("#DCE6ED")),
                              ("ALIGN",(0,0),(-1,-1),"CENTER"),("VALIGN",(0,0),(-1,-1),"MIDDLE"),
                              ("TOPPADDING",(0,0),(-1,-1),5),("BOTTOMPADDING",(0,0),(-1,-1),5)]))
])

add_slide("BLDC MOTOR", bullets([
    "BLDC stands for Brushless Direct Current motor.",
    "It works using magnetic interaction between the rotor and stator.",
    "Permanent magnets are fitted to the rotor, while electromagnets are on the stator.",
    "The ESC switches current through the windings to keep the motor rotating."
]) + [Spacer(1,8*mm), P("<b>Project motor specification:</b> 935 KV BLDC motor.", "BodyCustom")])

lift_rows = [["Motor rating (KV)","Lift capacity"],["2200","200 g"],["1400","400 g"],["935","780 g"],["770","1.3 kg"],["550","2.3 kg"],["330","3 kg"],["120","8 kg"],["100","12 kg"]]
add_slide("BLDC MOTOR: LIFT-CAPACITY DATA", [
    P("The following values are reproduced from the project source material.", "SmallCustom"),
    Spacer(1,4*mm),
    Table([[P(a,"TableHead") if i==0 else P(a,"TableBody"),
            P(b,"TableHead") if i==0 else P(b,"TableBody")] for i,(a,b) in enumerate(lift_rows)],
          colWidths=[80*mm,80*mm],
          style=TableStyle([("BACKGROUND",(0,0),(-1,0),navy),("ROWBACKGROUNDS",(0,1),(-1,-1),[pale,white]),
                            ("GRID",(0,0),(-1,-1),0.5,colors.HexColor("#DCE6ED")),
                            ("ALIGN",(0,0),(-1,-1),"CENTER"),("TOPPADDING",(0,0),(-1,-1),4),
                            ("BOTTOMPADDING",(0,0),(-1,-1),4)]))
])

add_slide("ELECTRONIC SPEED CONTROLLER (ESC)", bullets([
    "ESC stands for Electronic Speed Controller.",
    "It regulates the speed of the DC/BLDC motor.",
    "It controls how much electrical power is supplied to the motor.",
    "The source material also mentions dynamic braking and reversing options.",
    "Project specification: four 30 Amp ESC units, one for each motor."
]))

add_slide("PROPELLERS AND THRUST", bullets([
    "Propellers convert rotary motion into linear thrust.",
    "As the propeller spins, it creates airflow and provides lift for the aircraft.",
    "The source material identifies two propeller directions:",
    "Clockwise (CW) and Anticlockwise (CCW)."
]) + [Spacer(1,8*mm), P("<b>Key point:</b> The propellers generate the thrust that helps the drone rise and remain in the air.", "BodyCustom")])

add_slide("TRANSMITTER AND RECEIVER", [
    Table([
        [P("TRANSMITTER","CardTitle"),P("RECEIVER","CardTitle")],
        [P("A handheld electronic device that sends the pilot's commands wirelessly using radio signals.","CardBody"),
         P("A device mounted on the drone that receives radio signals and passes control information to the flight controller.","CardBody")]
    ], colWidths=[(W-48*mm)/2]*2, rowHeights=[14*mm,52*mm],
    style=TableStyle([("BACKGROUND",(0,0),(-1,-1),pale),("BOX",(0,0),(-1,-1),0.6,colors.HexColor("#DCE6ED")),
                      ("INNERGRID",(0,0),(-1,-1),1,white),("VALIGN",(0,0),(-1,-1),"TOP"),
                      ("LEFTPADDING",(0,0),(-1,-1),10*mm),("RIGHTPADDING",(0,0),(-1,-1),10*mm),
                      ("TOPPADDING",(0,0),(-1,-1),6*mm)])),
    Spacer(1,10*mm),
    P("<b>Project specification:</b> 2.4 GHz, 6-channel transmitter and receiver.", "BodyCustom")
])

add_slide("POWER CIRCUIT BOARD (PCB)", bullets([
    "The power circuit board distributes power from the battery to other drone components.",
    "It is usually connected to a power module.",
    "The source material specifies a 5 V output from the power module.",
    "It provides power connections for components such as ESCs and other modules."
]))

add_slide("AERODYNAMIC LIFT AND DRONE CONTROLS", [
    Table([
        [P("HOW LIFT IS GENERATED","CardTitle"),P("HOW DIRECTION IS CONTROLLED","CardTitle")],
        [P("Rotating propellers push air downward. The resulting thrust acts upward and helps the drone lift off.","CardBody"),
         P("The flight controller changes motor speeds to tilt and move the drone in the required direction.","CardBody")]
    ], colWidths=[(W-48*mm)/2]*2, rowHeights=[14*mm,43*mm],
    style=TableStyle([("BACKGROUND",(0,0),(-1,-1),pale),("BOX",(0,0),(-1,-1),0.6,colors.HexColor("#DCE6ED")),
                      ("INNERGRID",(0,0),(-1,-1),1,white),("VALIGN",(0,0),(-1,-1),"TOP"),
                      ("LEFTPADDING",(0,0),(-1,-1),8*mm),("RIGHTPADDING",(0,0),(-1,-1),8*mm),
                      ("TOPPADDING",(0,0),(-1,-1),5*mm)])),
    Spacer(1,7*mm),
    P("<b>Basic control inputs</b>","CardTitle"),
    Table([[P("Throttle","TableHead"),P("Pitch","TableHead"),P("Roll","TableHead"),P("Yaw","TableHead")],
           [P("Up / Down","TableBody"),P("Forward / Backward","TableBody"),P("Left / Right","TableBody"),P("Rotate left / right","TableBody")]],
          colWidths=[(W-48*mm)/4]*4,
          style=TableStyle([("BACKGROUND",(0,0),(-1,0),navy),("BACKGROUND",(0,1),(-1,1),pale),
                            ("GRID",(0,0),(-1,-1),0.5,colors.HexColor("#DCE6ED")),
                            ("ALIGN",(0,0),(-1,-1),"CENTER"),("TOPPADDING",(0,0),(-1,-1),8),
                            ("BOTTOMPADDING",(0,0),(-1,-1),8)]))
])

cost_rows = [
    ["Component","Specification","Estimated cost"],
    ["Frame","Carbon fibre","₹1,238"],
    ["Propellers","Carbon fibre (10×4.5)","₹300"],
    ["4 BLDC motors","935 KV","₹1,956"],
    ["4 ESC units","30 Amp","₹1,080"],
    ["Flight controller","DJI Naza V2, 6-channel","₹8,000"],
    ["Transmitter & receiver","2.4 GHz, 6-channel","₹4,000"],
    ["Battery","3S LiPo, 2200 mAh","₹1,500"],
    ["PCB","—","₹351"],
    ["Power module","5 V output","₹450"],
]
cost_table = Table([[P(v,"TableHead") if r==0 else P(v,"TableBody") for v in row]
                    for r,row in enumerate(cost_rows)],
                   colWidths=[48*mm,75*mm,35*mm],
                   style=TableStyle([("BACKGROUND",(0,0),(-1,0),navy),("ROWBACKGROUNDS",(0,1),(-1,-1),[pale,white]),
                                     ("GRID",(0,0),(-1,-1),0.5,colors.HexColor("#DCE6ED")),
                                     ("VALIGN",(0,0),(-1,-1),"MIDDLE"),("TOPPADDING",(0,0),(-1,-1),4),
                                     ("BOTTOMPADDING",(0,0),(-1,-1),4)]))
add_slide("PROJECT COST ESTIMATION", [
    cost_table,
    Spacer(1,7*mm),
    P("<font color='#2C8C91'><b>TOTAL ESTIMATED PROJECT COST: ₹18,875</b></font>", "SlideTitle"),
    P("Estimated amount based on the prices listed in the original project material.", "SmallCustom")
])

doc = SimpleDocTemplate(out_pdf, pagesize=landscape(A4),
                        rightMargin=18*mm, leftMargin=18*mm,
                        topMargin=17*mm, bottomMargin=15*mm,
                        title="Design and Development of Drone - Project Presentation",
                        author="Project Team")
doc.build(story, onFirstPage=header_footer, onLaterPages=header_footer)

# Verify output exists and page count
from pypdf import PdfReader
reader = PdfReader(out_pdf)
print(f"PDF created successfully: {out_pdf}")
print(f"Pages: {len(reader.pages)}")
